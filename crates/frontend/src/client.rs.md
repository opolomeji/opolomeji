# `crates/frontend/src/client.rs`

Backend RPC client abstraction (`BackendClient`) supporting both in-process `BackendService` calls and authenticated remote TCP connections.

## File Details

- **Lines:** 83
- **Size:** 3219 bytes

- **Enums:** `BackendClient`
- **Functions & Methods:** `new_in_process`, `new_remote`, `send`, `remote_client_sends_the_token`
- **Tests:** `remote_client_sends_the_token`
