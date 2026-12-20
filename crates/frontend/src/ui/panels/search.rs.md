# `crates/frontend/src/ui/panels/search.rs`

Workspace-wide Search & Replace panel (`SearchPanel`) backed by `SearchService`.

## Module Documentation

The Search side panel: a search box with match options, optional include/exclude
patterns, and the matches across the project grouped by file.

## File Details

- **Lines:** 654
- **Size:** 24874 bytes

- **Structs:** `SearchQuery`, `Group`, `SearchPanel`
- **Enums:** `SearchAction`, `Row`
- **Functions & Methods:** `INPUT_BG`, `INPUT_BORDER`, `HOVER_BG`, `SELECTED_BG`, `default`, `new`, `current_query`, `set_results`, `set_error`, `clear_results`, `start_search`, `show`, `show_status`, `show_results`, `input_box`, `small_toggle`, `icon_button`, `row_rect`, `file_row`, `line_row`, `result`, `groups_results_by_file_and_renders`, `typing_searches_after_a_pause`
- **Tests:** `groups_results_by_file_and_renders`, `typing_searches_after_a_pause`
