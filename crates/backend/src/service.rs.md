# `crates/backend/src/service.rs`

Central request dispatcher (152 lines) for `alcatrace-backend`.

## Contents

- **`BackendService`:** Holds `Arc<TerminalManager>` and `Arc<WorkspaceManager>` and implements `handle_request(Request) -> Response`, routing filesystem, search, terminal, workspace, and git requests.
