# `crates/frontend/src/webview_host/native.rs`

Native system WebView engine for the in-IDE browser (WebKit on macOS, WebView2 on Windows).

Unlike the Chromium engines, which paint off-screen and hand frames to egui, this embeds
the platform's own web view as a native child view of the IDE window. The OS compositor
draws and scrolls it directly, so scrolling, video and animations run at native speed.

Consequences of being a native view:

- egui positions it every frame via [`NativeWebView::show_at`]; it is hidden whenever the

## File Details

- **Lines:** 475
- **Size:** 20174 bytes

- **Structs:** `NativeWebView`
- **Functions & Methods:** `lock`, `engine_info`, `create`, `navigate`, `reload`, `go_back`, `go_forward`, `execute_script`, `request_dom_snapshot`, `open_devtools`, `focus`, `set_zoom`, `take_pending_navigation`, `extensions_version`, `set_extensions`, `take_ext_messages`, `pump_extensions`, `begin_frame`, `show_at`, `end_frame`, `handle_ipc`
