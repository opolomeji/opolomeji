# `crates/frontend/src/app.rs`

Top-level `IdeApp` state machine and `eframe::App` implementation orchestrating workspace, editor, dock layout, browser, terminal, AI panes, and backend communication.

## File Details

- **Lines:** 4159
- **Size:** 183390 bytes

- **Structs:** `IdeApp`
- **Enums:** `IndentProject`
- **Functions & Methods:** `new`, `ensure_gh_cli`, `poll_gh_setup`, `default_console_logs`, `default_network_requests`, `add_console_log`, `add_network_request`, `trigger_browser_navigate`, `ai_panes_on_left`, `show_ai_pane`, `show_claude_pane`, `show_second_brain_pane`, `toggle_side_tool`, `show_tool_covering_editor`, `show_ai_chat`, `editor_context`, `send_ai`, `stop_ai`, `start_terminal`, `close_terminal`, `run_tracked`, `run_in_terminal`, `handle_terminal_actions`, `open_workspace`, `scan_project`, `poll_project_scan`, `project_kind`, `primary_side_tool`, `close_workspace`, `changed_files`
- **Tests:** `close_pane_closes_the_pane_in_front_first`, `test_side_tool_toggle_and_explorer_collapse`, `test_side_toggle_bar_defaults_and_panel_isolation`, `test_sidebar_click_and_drag_resizing`, `a_side_tool_moves_the_ai_pane_next_to_the_explorer`
