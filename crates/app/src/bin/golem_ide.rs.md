# `crates/app/src/bin/golem_ide.rs`

Primary desktop IDE binary entrypoint (6 lines).

## Behavior

Configures `#![cfg_attr(all(windows, not(debug_assertions)), windows_subsystem = "windows")]` so release builds on Windows do not open a console window, and calls `alcatrace::run_app()`.
