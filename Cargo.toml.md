# `Cargo.toml`

Root Cargo workspace manifest (35 lines) for `alcatrace` (Ọpọlọ Méjì).

## Workspace Configuration

- **Resolver:** `"2"`
- **Members:**
  - `crates/core`
  - `crates/backend`
  - `crates/frontend`
  - `crates/app`
- **Workspace Package Metadata:** `version = "0.1.0"`, `edition = "2024"`, `license = "MIT OR Apache-2.0"`
- **Shared Dependencies:** `serde`, `serde_json`, `thiserror`, `anyhow`, `tracing`, `tracing-subscriber`, `tokio`, `notify`, `walkdir`, `open`.
