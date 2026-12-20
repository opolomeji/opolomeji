# `crates/core/src/types.rs`

Core domain data structures (171 lines) shared across the IDE workspace.

## Contents

- **Filesystem & Workspace:** `FileEntry`, `WorkspaceState`, `EditorTab` (with `to_rope()`), `ProblemDiagnostic`.
- **Terminal & AI:** `TerminalSessionInfo`, `AiMessage`.
- **Browser & DevTools:** `ConsoleLogEntry`, `ConsoleLogLevel`, `NetworkRequestEntry`, `HttpMethod`, `ViewportPreset` (`dimensions()`, `label()`), `WebExtensionInfo`, `Web3WalletState`, `Web3PendingRequest`.
