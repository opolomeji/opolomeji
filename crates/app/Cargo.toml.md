# `crates/app/Cargo.toml`

Cargo package manifest (53 lines) for the top-level `alcatrace` desktop application crate.

## Package & Targets

- **Package:** `alcatrace` (`default-run = "golem-ide"`)
- **Library target:** `src/lib.rs`
- **Binary targets:**
  - `golem-ide` (`src/bin/golem_ide.rs`) — primary desktop IDE executable
  - `golem` (`src/main.rs`) — CLI/alias launcher
  - `alcatrace` (`src/bin/alcatrace.rs`) — alternate binary name
  - `golem-ide-helper` (`src/bin/golem_ide_helper.rs`) — CEF subprocess helper (GPU/renderer/utility)
  - `bundle-golem` (`src/bin/bundle_golem.rs`) — macOS `.app` bundler for CEF builds
