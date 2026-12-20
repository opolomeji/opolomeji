# `crates/frontend/src/webview_host/mod.rs`

System WebView engine for the in-IDE browser. See [`native`] for the implementation.

On platforms without a supported system WebView (currently Linux), a stub with the same API
is compiled; creating it always fails, and the browser falls back to the Chromium engines.

## File Details

- **Lines:** 39
- **Size:** 1476 bytes

- **Submodules:** `ext_views`, `native`, `ext_views`, `stub`
- **Functions & Methods:** `set_waker`, `wake`
