# `crates/frontend/src/runs.rs`

Run history and execution tracking state for project commands and tasks.

## Module Documentation

Commands run from the Run pane: each one started in the user's shell, in the project
folder, with its output, run time and exit status kept for the pane to show.

## File Details

- **Lines:** 442
- **Size:** 15908 bytes

- **Structs:** `LogLine`, `Run`
- **Enums:** `Stream`, `Level`, `RunState`, `Msg`
- **Functions & Methods:** `start`, `is_running`, `duration`, `poll`, `stop`, `push`, `log_text`, `last_line`, `drop`, `shell_command`, `kill`, `read_lines`, `clean_line`, `level`, `format_duration`, `wait`, `lines_are_cleaned_and_rated`, `runs_keep_output_time_and_exit_code`, `stop_ends_the_program_and_what_it_started`, `a_missing_folder_fails_to_start`, `the_log_keeps_the_newest_lines`
- **Tests:** `lines_are_cleaned_and_rated`, `runs_keep_output_time_and_exit_code`, `stop_ends_the_program_and_what_it_started`, `a_missing_folder_fails_to_start`, `the_log_keeps_the_newest_lines`
