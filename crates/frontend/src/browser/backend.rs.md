# `crates/frontend/src/browser/backend.rs`

Browser backend abstraction layer decoupling CEF and rendering engines from egui.

## File Details

- **Lines:** 87
- **Size:** 3620 bytes

- **Traits:** `BrowserBackend`
- **Functions & Methods:** `name`, `is_available`, `create_browser`, `navigate`, `reload`, `stop`, `go_back`, `go_forward`, `execute_javascript`, `resize`, `send_input`, `close_browser`, `dispatch_command`, `get_latest_frame`, `poll_events`, `shutdown`
