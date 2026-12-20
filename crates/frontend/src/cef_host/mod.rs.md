# `crates/frontend/src/cef_host/mod.rs`

CEF host process and helper-process entrypoint (`run_helper_process`) managing embedded Chromium.

## Module Documentation

Embedded Chromium engine built on the Chromium Embedded Framework (CEF).

Chromium runs inside the IDE process tree (browser process = the IDE, plus CEF
helper subprocesses for GPU / renderer / network) using windowless off-screen
rendering. Painted frames are copied into [`ChromiumSharedState`], the same
structure the headless-Chrome CDP engine fills, so the browser panel and the
DevTools panels work unchanged with either engine.

## File Details

- **Lines:** 516
- **Size:** 16650 bytes

- **Submodules:** `handlers`, `input`
- **Structs:** `BrowserEntry`, `ViewGeometry`, `EmbeddedBrowser`, `CefRuntime`
- **Enums:** `HostCommand`
- **Functions & Methods:** `new`, `get`, `set`, `lock`, `request_repaint`, `enqueue`, `is_ready`, `info`, `set_repaint_context`, `pump`, `create`, `send`, `drop`, `resolve_navigation_target`, `apply`, `create_browser`, `apply_command`, `init`, `drop`, `run_helper_process`, `cache_root_dir`, `mark_context_ready`, `mark_browser_closed`
