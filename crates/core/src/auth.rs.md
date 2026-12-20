# `crates/core/src/auth.rs`

Authentication primitives (88 lines) for the standalone `alcatrace-backend` TCP server.

## Contents

- **Constants:** `TOKEN_ENV` (`"ALCATRACE_TOKEN"`), `MIN_TOKEN_LEN` (`16`).
- **Types:** `AuthLine` — first-line JSON authentication handshake required on every connection (also mitigates cross-protocol browser POST attacks).
- **Functions:** `token_file`, `token_from_env`, `client_token`, `tokens_match` (constant-time-style comparison).
- **Tests:** `tokens_match_only_when_equal`, `auth_line_is_strict`.
