# `crates/frontend/src/cef_host/handlers.rs`

CEF host-side callback handlers for browser lifecycle, display, load, and request events.

## Module Documentation

CEF callback handlers. They translate Chromium events into [`ChromiumSharedState`]
updates, mirroring what the CDP engine extracts from DevTools protocol events.

## File Details

- **Lines:** 536
- **Size:** 19137 bytes

- **Functions & Methods:** `push_console`, `request_dom_snapshot`, `cef_string`, `short_source`, `build_app`, `build_client`
