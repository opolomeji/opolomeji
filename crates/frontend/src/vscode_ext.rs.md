# `crates/frontend/src/vscode_ext.rs`

VS Code extensions (also what Antigravity, Cursor, VSCodium and Windsurf install): found
on Open VSX (the registry Antigravity uses), in a `.vsix` file, or in an editor's own
extensions folder.

Ọpọlọ Méjì has no VS Code extension host, so an extension that runs code (`main` /
`browser` in its package.json) cannot work here. What does work is declarative:
color themes (used for syntax colors) and TextMate grammars with their languages (turned
into syntect syntaxes). A few well-known code extensions are supported natively: Ọpọlọ Méjì

## File Details

- **Lines:** 1891
- **Size:** 80995 bytes

- **Structs:** `Verdict`, `ThemeContrib`, `GrammarContrib`, `VsCodeExtension`, `Registry`, `RegistryEntry`, `VsCodeStore`, `MarketItem`, `MarketplaceBuild`, `LocalExt`, `Converter`
- **Enums:** `VsInstallSource`, `Store`
- **Functions & Methods:** `partial`, `native_support`, `bundled_claude`, `bundled_prettier`, `contribution_name`, `arr`, `usable_grammar`, `assess`, `localize`, `read_package`, `ext_id`, `read_extension`, `default_dir`, `load`, `load_in`, `save`, `save_settings`, `add`, `set_enabled`, `uninstall`, `set_active_theme`, `set_format_on_save`, `set_vs_marketplace`, `prettier_bundle`, `claude_bundle`, `active_builtin_theme`, `active_theme_contrib`, `describe`, `install`, `vsix_target_platform`
- **Tests:** `results_from_both_stores_alternate_and_open_vsx_wins_a_tie`, `a_marketplace_build_is_the_newest_release_for_this_computer`, `the_marketplace_setting_is_saved_and_off_by_default`, `old_settings_move_to_the_settings_file`, `decides_what_can_run`, `jsonc_and_colors`, `installs_themes_and_grammars_and_refuses_code`, `every_builtin_theme_loads`, `the_brand_theme_uses_the_brand_palette`
