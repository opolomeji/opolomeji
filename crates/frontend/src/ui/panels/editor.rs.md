# `crates/frontend/src/ui/panels/editor.rs`

Multi-tab code editor panel with rope-backed text editing, syntax highlighting, line numbers, code folding, and find/replace.

## File Details

- **Lines:** 1854
- **Size:** 77963 bytes

- **Structs:** `TabFolds`, `FoldedBuffer`, `EditorPanel`, `FindBar`
- **Enums:** `EditorAction`, `FoldRequest`
- **Functions & Methods:** `default`, `new`, `open_find`, `find_step`, `find_is_open`, `set_highlighting`, `reveal`, `show`, `show_tab_bar`, `start_format`, `poll_format`, `show_tab`, `show_body`, `apply_fold_request`, `active_rope`, `rope_stats`, `byte_to_line_col`, `selection_in`, `lines_count`, `line_range`, `paint_line_number`, `paint_chevron`, `selected_target`, `innermost_region`, `reset_text_edit`, `find_matches`, `show_find_bar`, `char_index`, `byte_index`, `render_close_button`
- **Tests:** `the_blank_page_shows_the_name_and_slogan`, `the_selection_is_read_as_lines`, `find_matches_ignore_case_and_keep_byte_offsets`, `test_editor_caching_and_fast_gutter`, `selecting_a_whole_block_picks_its_test_target`, `test_editor_finds_test_targets_and_shows_tester`, `test_folding_keeps_content_and_shows_view`, `test_editor_rope_large_file_and_cursor_mapping`
