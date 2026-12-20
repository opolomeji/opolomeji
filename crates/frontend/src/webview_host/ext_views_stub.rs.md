# `crates/frontend/src/webview_host/ext_views_stub.rs`

Without a system WebView there is nothing to run extension pages in; the runtime still
answers content scripts, and popups simply don't open.

## File Details

- **Lines:** 28
- **Size:** 844 bytes

- **Structs:** `ExtViews`
- **Functions & Methods:** `new`, `sync`, `take_messages`, `take_navigations`, `take_errors`, `run`, `open_devtools`, `begin_frame`, `place`, `end_frame`
