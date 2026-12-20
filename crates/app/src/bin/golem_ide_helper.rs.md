# `crates/app/src/bin/golem_ide_helper.rs`

Chromium Embedded Framework (CEF) subprocess helper binary (9 lines).

## Behavior

Executes `alcatrace_frontend::cef_host::run_helper_process()` and exits with its status code. Bundled into `golem-ide Helper*.app` inside `Contents/Frameworks` on macOS for CEF's GPU, renderer, network, and utility processes.
