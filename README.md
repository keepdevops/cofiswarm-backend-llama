# cofiswarm-backend-llama

Go client library that implements the Cofiswarm `InferenceBackend` contract against a [llama.cpp](https://github.com/ggerganov/llama.cpp) `llama-server` OpenAI-compatible HTTP endpoint (streaming chat, embeddings, and health).

Part of [Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/).

**Author:** Bret Kuhne, Coficube LLC · **License:** [Apache-2.0](LICENSE)

## What it does

This repo is a **library**, not a server or CLI. Import `pkg/llama` from other Go Cofiswarm modules.

| Type | Role |
|------|------|
| [`llama.Backend`](pkg/llama/backend.go) | Full [`backend.InferenceBackend`](https://github.com/keepdevops/cofiswarm-backend-sdk/blob/main/pkg/backend/backend.go): `GenerateStream`, `Embed`, `Health`, `Close` |
| [`llama.Client`](pkg/llama/client.go) | Smaller helper: non-streaming `Chat` plus `Health` |

Against a running `llama-server`, the package calls:

- `POST /v1/chat/completions` — streaming SSE for `Backend.GenerateStream`; non-streaming JSON for `Client.Chat`
- `POST /v1/embeddings` — `Backend.Embed` (server must be started with `--embedding`)
- `GET /health` — liveness for both types

`Backend` keeps a distinct `system` message when `SystemPrompt` is set (llama-server honours that role). Connection and non-200 HTTP failures return Go errors so callers can mark an agent unavailable.

## How it fits in Cofiswarm

Cofiswarm Go repos are self-supporting modules of the larger local multi-agent workbench. This module is the **llama.cpp** peer of `cofiswarm-backend-mlx`: both satisfy `cofiswarm-backend-sdk`'s `InferenceBackend` interface so orchestration can talk to either engine the same way.

Module path: `github.com/keepdevops/cofiswarm-backend-llama`  
Depends on: `github.com/keepdevops/cofiswarm-backend-sdk` (pinned in `go.mod`)

## Requirements

- Go **1.25** or newer (`go 1.25.0` in `go.mod`)
- Network access to pull `cofiswarm-backend-sdk` (or a replace directive to a local checkout)
- A reachable `llama-server` for real inference (unit tests use `httptest` mocks and do not start llama.cpp)

## Install / build

```bash
git clone https://github.com/keepdevops/cofiswarm-backend-llama.git
cd cofiswarm-backend-llama
go mod download
go build ./...
```

As a dependency from another module:

```bash
go get github.com/keepdevops/cofiswarm-backend-llama@latest
```

There is no `main` package and no installed binary; `go build ./...` only type-checks and compiles the library packages.

## Usage

### Tests and layout check (verified in this environment)

```bash
make test
# equivalent pieces:
./test/scripts/assert-layout.sh backend-llama
go test ./...
```

`make test` runs the standalone directory layout assert, then `go test ./...`. Both passed here.

### Library sketch

```go
package main

import (
	"context"
	"fmt"

	"github.com/keepdevops/cofiswarm-backend-llama/pkg/llama"
	"github.com/keepdevops/cofiswarm-backend-sdk/pkg/backend"
)

func main() {
	b := llama.NewBackend("127.0.0.1", 8080, "scout", "You are Scout.", 64, 0.2)
	h := b.Health(context.Background())
	fmt.Printf("ok=%v detail=%q\n", h.OK, h.Detail)

	_ = b.GenerateStream(context.Background(),
		backend.GenerateRequest{Prompt: "say hi"},
		func(c backend.TokenChunk) error {
			if c.Done {
				return nil
			}
			fmt.Print(c.Text)
			return nil
		})

	c := llama.New("127.0.0.1", 8080)
	text, err := c.Chat(context.Background(), "be terse", "review this", 64)
	fmt.Println(text, err)
}
```

With no `llama-server` on `:8080`, `Health` reports failure (verified):  
`ok=false` with a connection-refused detail. Streaming chat and embeddings need a live server.

## Configuration

This package **does not read config files, env vars, or XDG paths**. Callers pass settings into constructors / exported fields.

### `llama.NewBackend(host, port, agentID, systemPrompt, maxTokens, temperature)`

| Field | Default when empty / zero |
|-------|---------------------------|
| `Host` | `127.0.0.1` |
| `Port` | `8080` |
| `MaxTokens` | `512` (`backend.DefaultMaxTokens`) when `<= 0` |
| `Temperature` | `0.2` when the constructor arg is `0` (so temperature `0` cannot be selected via `NewBackend`) |
| HTTP client timeout | `300s` (streaming) |
| Health probe timeout | `5s` |

Per-request overrides on `GenerateStream`: `req.MaxTokens` / `req.Temperature` when non-zero; `req.Stop` when non-empty. Requests always set `cache_prompt: true` and `stream: true`.

### `llama.New(host, port)` (`Client`)

| Field | Default |
|-------|---------|
| `Host` / `Port` | `127.0.0.1` / `8080` |
| `Timeout` / HTTP client | `120s` |
| `Chat` `maxTokens` | `512` when `<= 0` |
| `Chat` stop sequences | `""`, `<|im_start|>`, `<|eot_id|>` (always sent) |

### Test sandbox only

`test/scripts/env.sh` points `XDG_CONFIG_HOME` / `XDG_DATA_HOME` / `XDG_STATE_HOME` (and related `COFISWARM_*` roots) at `test/standalone/` for integration harnesses. The library code itself never resolves those paths. Layout dirs live under `test/standalone/{opt,config,share,state,run}/cofiswarm/...`.

## Status / limitations

- **Working (covered by unit tests):** `Backend.GenerateStream` SSE deltas + final `Done` chunk, emit-error abort, `Embed` success and vector-count mismatch, `Health` / `Close`, `Client.Chat` + `Health`.
- **No live llama-server integration tests** in this repo; HTTP is mocked with `httptest`.
- **No CLI, daemon, or model launcher** — you must run `llama-server` yourself (embeddings need `--embedding`).
- **`Close()` is a no-op** (HTTP client needs no teardown).
- **`NewBackend(..., temperature=0)` treats `0` as “use 0.2”**; same for zero `req.Temperature` / `req.MaxTokens` inside `GenerateStream`.
- **`Backend.GenerateStream` does not send default stop sequences** unless `req.Stop` is set; `Client.Chat` always sends its fixed stop list (including an empty string).
- **`spec/`** holds C++ reference material (`inference_backend.h`, HTTP complete reference, and a large `streaming.md` that is actually C++ stream helpers). It is **not built or imported** by the Go module.
- Package comments still mention a historical Python `LlamaClient`; **Python was removed** from this repo (Go-only).
- **No GitHub Actions workflow** in-tree (removed earlier).

## License

Apache License 2.0. See [LICENSE](LICENSE). Copyright 2026 Bret Kuhne, Coficube LLC.
