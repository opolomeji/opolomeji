# `crates/frontend/src/api_scan.rs`

Reads an open project to decide what kind of app it is and, for API
projects, which HTTP endpoints it serves.

Detection is static: manifests (package.json, Cargo.toml, go.mod, ...) say
which frameworks are used, and route declarations in the source give the
endpoints. Request bodies are inferred where the handler names a body type
(a pydantic model, `Json<T>`, `@Body() dto: T`, `@RequestBody T`, a Go
struct passed to a JSON decoder) or reads fields off `req.body`.

## File Details

- **Lines:** 1842
- **Size:** 64107 bytes

- **Structs:** `Endpoint`, `ProjectScan`, `Source`
- **Enums:** `ProjectKind`
- **Functions & Methods:** `shows_web`, `shows_run`, `shows_api`, `params`, `takes_body`, `scan`, `method_rank`, `walk`, `is_manifest`, `classify_manifest`, `has_toml_dep`, `has_dir_named`, `has_blade_views`, `has_erb_views`, `default_port`, `collect_types`, `block_lines`, `collect_fns`, `example_body`, `object_json`, `names_json`, `example_value`, `push`, `routes_in`, `apply_prefixes`, `resolve_js`, `js_body_fields`, `next_file_route`, `route_segments`, `normalize_path`
- **Tests:** `express_api_is_an_api_with_bodies_from_req_body`, `express_router_prefixes_follow_app_use`, `react_native_app_is_not_a_website`, `react_app_is_web_and_client_calls_are_not_endpoints`, `fastapi_bodies_come_from_pydantic_models_and_router_prefixes`, `axum_routes_find_json_bodies_through_their_handlers`, `next_app_with_route_handlers_is_full_stack`, `spring_go_and_laravel_routes`, `spring_yaml_port_is_read`, `folder_that_is_neither_web_nor_api_is_other`, `graphql_servers_get_a_graphql_endpoint`, `paths_normalise`
