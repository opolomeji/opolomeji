# `crates/frontend/src/chromium.rs`

External/headless Chromium engine integration (`ChromiumEngine`, `ChromiumSharedState`) for screencast frames, DOM snapshots, navigation, and input dispatch.

## File Details

- **Lines:** 1204
- **Size:** 56140 bytes

- **Structs:** `ChromiumInfo`, `ScreencastFrame`, `ChromiumDomSnapshot`, `ChromiumSharedState`, `ChromiumEngine`
- **Enums:** `ChromiumCommand`, `EngineBackend`
- **Functions & Methods:** `detect_chromium`, `get_executable_version`, `default`, `drop`, `launch`, `launch_embedded`, `is_embedded`, `dispatch`, `navigate`, `reload`, `go_back`, `go_forward`, `resize`, `send_mouse`, `send_key`, `execute_script`, `request_dom_snapshot`, `get_current_timestamp`, `run_cdp_worker`, `get_custom_welcome_page_html`, `get_custom_welcome_page_data_url`, `get_custom_error_page_html`, `get_custom_error_page_data_url`, `the_home_page_is_dark_self_contained_and_has_an_address_box`, `test_detect_chromium`, `test_chromium_shared_state_scale_factor`, `test_chromium_command_resize_scale_factor`
- **Tests:** `the_home_page_is_dark_self_contained_and_has_an_address_box`, `test_detect_chromium`, `test_chromium_shared_state_scale_factor`, `test_chromium_command_resize_scale_factor`
