# `crates/frontend/src/settings_file.rs`

The IDE's settings, in one file: `~/.alcatrace/settings.json`.

Every change made in Settings is written here at once, and the app reads it when it
starts, before its first frame, so it opens the way it was left:

```json
{
"language": "yo",
```

## File Details

- **Lines:** 181
- **Size:** 6679 bytes

- **Structs:** `ColorTheme`, `Settings`
- **Functions & Methods:** `theme_pair`, `set_theme_pair`, `default_path`, `read`, `load`, `update`, `write`, `temp`, `settings_are_kept_between_starts`, `a_hand_edited_file_is_read_and_unknown_keys_are_kept`, `a_broken_file_is_moved_aside_not_lost`
- **Tests:** `settings_are_kept_between_starts`, `a_hand_edited_file_is_read_and_unknown_keys_are_kept`, `a_broken_file_is_moved_aside_not_lost`
