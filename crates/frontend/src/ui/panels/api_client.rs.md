# `crates/frontend/src/ui/panels/api_client.rs`

The API tool: the open project's HTTP endpoints, each with an editable
request (path parameters, query, headers, JSON body), the matching curl
command, and a Send button that makes the request and shows the response.

## File Details

- **Lines:** 759
- **Size:** 27415 bytes

- **Structs:** `ApiResponse`, `Draft`, `ApiClientPanel`
- **Enums:** `ApiClientAction`
- **Functions & Methods:** `method_color`, `sh_quote`, `curl_command`, `parse_headers`, `encode_segment`, `build_url`, `send`, `chip`, `section`, `new`, `poll`, `draft_for`, `show`, `request_view`, `curl_quotes_and_lists_headers_and_body`, `urls_fill_params_and_query`, `unreachable_server_is_reported`
- **Tests:** `curl_quotes_and_lists_headers_and_body`, `urls_fill_params_and_query`, `unreachable_server_is_reported`
