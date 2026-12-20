# `crates/backend/src/filesystem/mod.rs`

Filesystem operations service (170 lines) for reading, writing, and managing workspace files and directories.

## Contents

- **`FilesystemService`:** Implements `read_dir_tree` / `scan_dir` (with depth limit), `read_file`, `write_file`, `create_file`, `create_dir`, `delete_path`, `rename_path`, and `reveal_in_os`.
