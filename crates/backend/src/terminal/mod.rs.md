# `crates/backend/src/terminal/mod.rs`

PTY terminal session manager (329 lines) using `portable-pty`.

## Contents

- **Constants:** `OUTPUT_LIMIT = 1 MiB` ring buffer per session.
- **Types:** `OutputLog` (incremental byte-offset reader), `TerminalSession` (with `Drop` cleanup), `TerminalChunk`, `TerminalManager`.
- **Operations:** `create_session`, `write_to_session`, `read_output`, `read_since`, `resize_session`, `kill_session`, `default_shell`.
- **Tests:** `output_log_reads_incrementally_and_after_trimming`, `session_runs_commands_and_reports_exit`.
