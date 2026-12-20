# `crates/backend/src/workspace/mod.rs`

Thread-safe workspace state manager (45 lines).

## Contents

- **`WorkspaceManager`:** Wraps `Arc<Mutex<WorkspaceState>>` and provides `set_root`, `get_state`, `add_open_file`, and `close_file`.
