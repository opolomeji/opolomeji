# `crates/frontend/src/ui/panels/extensions_sidebar.rs`

VS Code / Open VSX extensions sidebar panel for searching, assessing compatibility, and installing extensions.

## Module Documentation

The Extensions side panel, in two tabs kept apart:

- IDE: VS Code / Antigravity extensions (installed, Open VSX matches while searching,
  those in your other editors) and the IDE's built-in features.
- Browser: wallets and Chrome / Firefox extensions for the IDE browser, and web3
  marketplace matches while searching.

Each card shows the logo, name, version, description and state.
Clicking a card selects it; its details and controls show beside the list

## File Details

- **Lines:** 1105
- **Size:** 48110 bytes

- **Structs:** `ExtensionsData`, `BuiltIn`, `ExtensionsSidebar`, `Card`
- **Enums:** `ExtensionsSidebarAction`, `ExtensionRef`, `ExtensionScope`, `StoreKind`, `Logo`
- **Functions & Methods:** `HOVER_BG`, `scope`, `logo_slug`, `DISABLED_GREY`, `vscode_logo`, `vscode_badge`, `market_logo`, `local_logo`, `verdict_badge`, `browser_logo`, `browser_badge`, `web3_logo`, `web3_badge`, `builtin_logo`, `new`, `matches`, `is_selected`, `open_vsx_query`, `scope_tabs`, `show`, `section`, `empty`, `vs_marketplace_toggle`, `store_item_info`, `paint_logo`, `paint_card`, `install_button`, `header_button`, `ext`, `filters_and_renders`
- **Tests:** `filters_and_renders`
