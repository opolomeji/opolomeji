# `crates/frontend/src/ui/panels/browser.rs`

Full in-IDE `BrowserPanel` with built-in HTML/CSS/JS runtime (`BrowserJsRuntime`), DOM parsing, layout/rendering, tabs, and DevTools integration.

## File Details

- **Lines:** 9557
- **Size:** 410568 bytes

- **Structs:** `LoadedPage`, `ScriptAnimation`, `JsFunction`, `BrowserJsRuntime`, `BrowserPanel`, `ElementStyle`
- **Enums:** `BrowserAction`, `ParsedDomNode`
- **Functions & Methods:** `is_truthy`, `split_js_args`, `find_top_level_binary_op`, `find_top_level_ternary`, `new`, `register_function`, `call_function`, `eval_expr`, `execute_script`, `split_statements`, `update`, `default`, `new`, `ensure_native_webview`, `set_native_early_script`, `begin_native_frame`, `end_native_frame`, `check_chromium_init`, `ensure_chromium_started`, `get_form_input`, `set_form_input`, `show`, `get_extension_display_label`, `get_wallet_display_label`, `render_navbar`, `render_web3_toolbar`, `render_chromium_canvas`, `draw_chromium_texture_and_events`, `render_chromium_missing_state`, `render_chromium_error_state`
- **Tests:** `the_toolbars_stay_inside_their_pane_at_any_width`, `test_browser_navigation_and_history`, `test_normalize_url`, `test_extract_html_title`, `test_extract_search_query`, `test_extract_clean_text`, `test_extract_clean_text_with_multibyte_utf8_copyright`, `test_parse_html_to_dom`, `test_css_color_parsing`, `test_css_stylesheet_and_element_styling`, `test_modern_web_element_parsing`, `test_resolve_url`, `test_olympus_dao_support`, `test_uniswap_support`, `test_css_animation_and_flex_parsing`, `test_nested_dom_container_hierarchy`, `test_js_runtime_and_timers`, `test_dom_input_and_textarea_parsing`, `test_browser_form_inputs_state`, `test_browser_top_navbar_active_wallet_extensions`
