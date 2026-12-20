# `crates/backend/tests/service_tests.rs`

Backend integration tests (121 lines).

## Tests

- `test_filesystem_operations` — exercises `CreateFile`, `WriteFile`, `ReadFile`, and directory operations through `BackendService::handle_request`.
- `test_terminal_lifecycle` — exercises PTY session creation, command execution, output reading, and cleanup.
