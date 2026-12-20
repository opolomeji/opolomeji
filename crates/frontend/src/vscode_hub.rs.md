# `crates/frontend/src/vscode_hub.rs`

The IDE's VS Code extension state, apart from the UI: installed extensions, the Open
VSX search, whether extensions found there or in local editors can run here, installs,
and rebuilding the editor's syntaxes and color theme. Slow work runs on threads.

## File Details

- **Lines:** 248
- **Size:** 9371 bytes

- **Structs:** `VsCodeHub`
- **Enums:** `MarketState`, `HubEvent`, `Msg`
- **Functions & Methods:** `new`, `offline`, `busy`, `scan_local`, `set_query`, `set_vs_marketplace`, `check`, `install`, `poll`, `rebuild_highlighting`
