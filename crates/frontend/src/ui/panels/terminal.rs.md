# `crates/frontend/src/ui/panels/terminal.rs`

The bottom panel: interactive terminals (real VT100/xterm emulators, one
per tab, each drawing its shell's screen and sending every key straight to
its PTY), plus the Problems and Output tabs.

## File Details

- **Lines:** 1303
- **Size:** 48063 bytes

- **Structs:** `TermSession`, `TerminalPanel`, `CellStyle`
- **Enums:** `BottomTab`, `TerminalAction`
- **Functions & Methods:** `DEFAULT_FG`, `DEFAULT_BG`, `CURSOR_COLOR`, `new`, `write`, `resize_action`, `feed`, `screen_text`, `clear`, `set_size`, `scroll`, `handle_keyboard`, `selection_bounds`, `selected_text`, `paint_screen`, `default`, `get_user_home_dir`, `set_current_directory`, `new`, `add_session`, `replace_session`, `remove_session`, `session_mut`, `active`, `show`, `render_title_bar`, `render_session_tabs`, `render_terminal_body`, `render_problems_body`, `render_output_body`
- **Tests:** `initial_state`, `new_tabs_keep_the_others_and_can_be_switched_and_closed`, `feed_draws_colored_text_and_handles_cursor_moves`, `feed_answers_cursor_position_and_device_queries`, `keys_map_to_terminal_sequences`, `palette_covers_cube_and_grays`, `selection_copies_text_between_cells`, `scrollback_moves_through_history`, `panel_renders_and_reports_its_size`
