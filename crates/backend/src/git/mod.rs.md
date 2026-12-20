# `crates/backend/src/git/mod.rs`

Git service (1,545 lines) backing the IDE's Source Control panel via the `git` CLI.

## Contents

- **Constants:** `LOG_LIMIT = 400`, `FILE_LIMIT = 3000`, `NETWORK_TIMEOUT = 180s`, `LOCAL_TIMEOUT = 60s`.
- **Types:** `GitService`, `LastChange`, `GhSession`, `UndoMode`, `IfPushed`.
- **Operations:** `handle`, `repo_state`, `parse_status`, `parse_log`, `commit`, `unstage`, `push`, `checkout`, `merge`, `rebase`, `cherry_pick`, `continue_op`, `abort_op`, undo/redo, and GitHub CLI auth/repo integration.
- **Tests:** 5 integration tests covering status/commit/branches/graph, staged-only commits, merge/rebase/cherry-pick, undo/redo, and renames/conflicts.
