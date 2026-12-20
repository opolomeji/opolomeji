# `crates/frontend/src/ui/panels/run_panel.rs`

Run & Debug panel (`RunPanel`) for launching project scripts/commands and viewing live output.

## Module Documentation

The Run tool, for projects that are neither a website nor an HTTP API: what the project
is, the commands it can be built, run and tested with, and the runs started from here,
each with its output, run time and exit status. Clicking a run shows its whole log.

## File Details

- **Lines:** 1045
- **Size:** 46659 bytes

- **Structs:** `RunPanel`
- **Enums:** `RunAction`, `SidebarAction`, `Show`, `CommandClick`, `RowClick`
- **Functions & Methods:** `new`, `start`, `open_run`, `running`, `poll`, `show`, `sidebar`, `command_row`, `details`, `run_row`, `eq`, `log_row`, `paint_line`, `plural`, `short_time`, `state_color`, `state_icon`, `level_color`, `status_pill`, `chip`, `fact`, `section_heading`, `runs_are_kept_newest_first_and_trimmed`, `draw`, `a_run_opens_to_its_log_and_a_line_to_its_full_text`, `the_run_and_debug_sidebar_lists_runs_and_starts_commands`, `times_read_short`
- **Tests:** `runs_are_kept_newest_first_and_trimmed`, `a_run_opens_to_its_log_and_a_line_to_its_full_text`, `the_run_and_debug_sidebar_lists_runs_and_starts_commands`, `times_read_short`
