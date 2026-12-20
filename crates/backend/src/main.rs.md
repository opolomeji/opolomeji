# `crates/backend/src/main.rs`

Standalone `alcatrace-backend` server binary entrypoint (31 lines, `#[tokio::main]`).

## Behavior

Reads `HOST` (default `127.0.0.1`) and `PORT` (default `4040`), resolves or generates the authentication token via `resolve_token`, prints connection instructions, and runs `BackendServer` with `BackendService`.
