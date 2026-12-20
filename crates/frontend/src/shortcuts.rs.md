# `crates/frontend/src/shortcuts.rs`

The IDE's keyboard shortcuts: one list, used both to handle the keys and to show them in
the shortcuts window and in tooltips.

They follow VS Code's defaults (and Chrome's for the browser's developer tools), with the
keys of each platform: a shortcut has its macOS keys and its Windows / Linux keys, and
may have more than one way to press it (Cmd+Shift+P or F1), or two key presses in a row
(Cmd+K then Cmd+S). `COMMAND` is Cmd on macOS and Ctrl elsewhere; `CTRL` is Ctrl on both.

## File Details

- **Lines:** 526
- **Size:** 18492 bytes

- **Structs:** `Shortcut`
- **Enums:** `Keys`
- **Functions & Methods:** `keys`, `is_pressed`, `take`, `begin_frame`, `begin_frame_on`, `consume`, `consume_on`, `second_key_of`, `format_keys`, `all_labels`, `label`, `with_keys`, `press`, `consume`, `begin_frame`, `shortcuts_match_exactly`, `each_platform_has_its_own_keys`, `two_key_shortcuts_wait_for_the_second_key`, `no_two_shortcuts_share_keys_on_a_platform`, `keys_are_written_for_each_platform`, `every_group_and_description_is_translated`
- **Tests:** `shortcuts_match_exactly`, `each_platform_has_its_own_keys`, `two_key_shortcuts_wait_for_the_second_key`, `no_two_shortcuts_share_keys_on_a_platform`, `keys_are_written_for_each_platform`, `every_group_and_description_is_translated`
