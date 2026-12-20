# `crates/core/src/protocol.rs`

JSON-tagged RPC protocol definitions (303 lines) shared between `alcatrace-backend` and `alcatrace-frontend`.

## Contents

- **`Request` enum:** Tagged (`method`, `params`) variants for filesystem (`Ping`, `ReadDir`, `ReadFile`, `WriteFile`, `CreateFile`, `CreateDir`, `DeletePath`), search, terminal PTY sessions, workspace state, and Git operations.
- **`Response` enum:** Corresponding response variants.
- **Git protocol types:** `GitOp`, `GitOperation`, `GitOperationKind`, `GitReply`, `GitUndo`, `GhLoginState`, `GitRepoState`, `GitFileChange`, `GitCommit`, `GitIdentity`, `GitAccount`, and `SearchResult`.
