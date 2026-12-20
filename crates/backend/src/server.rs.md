# `crates/backend/src/server.rs`

Authenticated TCP JSON-lines server (274 lines) for `alcatrace-backend`.

## Contents

- **Constants:** `MAX_LINE = 64 MiB`, `AUTH_TIMEOUT = 10s`.
- **Types:** `BackendServer`, `TokenSource` (`Env` or `File`).
- **Behavior:** Requires `AuthLine` token verification on every connection before dispatching `Request` lines to `BackendService` and returning `Response` lines.
- **Tests:** 5 tests covering token enforcement, HTTP cross-protocol rejection, non-loopback `ALCATRACE_TOKEN` requirement, random token generation, and private token file permissions.
