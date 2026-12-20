# `crates/frontend/src/webview_host/ext_views.rs`

Web views for browser extensions' own pages: one hidden view per background script, and
one per popup or window an extension opens. Pages load from `golem-extension://<id>/`,
served from the extension's folder, with the `chrome` layer added before their scripts.
What they post goes to [`ExtViews::take_messages`]; links to web pages go to
[`ExtViews::take_navigations`] (they open in the IDE browser).

## File Details

- **Lines:** 234
- **Size:** 8768 bytes

- **Structs:** `Placed`, `ExtViews`
- **Functions & Methods:** `lock`, `new`, `sync`, `build`, `take_messages`, `take_navigations`, `take_errors`, `run`, `open_devtools`, `begin_frame`, `place`, `end_frame`, `respond`
