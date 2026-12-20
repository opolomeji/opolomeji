# `crates/frontend/src/browser/ext_runtime.rs`

Extension runtime host executing `chrome.*` APIs, message passing, and storage for loaded browser extensions.

## Module Documentation

Runs installed browser extensions beyond their content scripts: the background script
(service worker), the toolbar popup and the windows an extension opens
(`chrome.windows.create`), with messaging between them and the page, `chrome.storage`
kept by the IDE, and native messaging.

This module is the platform-independent part: it decides what each message does and
returns what to deliver where ([`Out`]). `webview_host::ext_views` runs the extension's
pages in web views and carries messages to and from [`Runtime::handle`].

## File Details

- **Lines:** 1735
- **Size:** 72532 bytes

- **Structs:** `ExtWindow`, `Ext`, `Pending`, `Port`, `Runtime`, `NativePort`, `NativeHub`
- **Enums:** `Ctx`, `WindowKind`, `Out`, `NativeEvent`
- **Functions & Methods:** `new`, `default_data_dir`, `set_waker`, `set_extensions`, `set_page`, `backgrounds`, `ext_files`, `ext_name`, `has_popup`, `page_shim`, `window_closed_by_user`, `open_popup`, `take_out`, `handle`, `api`, `ext_contexts`, `deliver`, `reply`, `send`, `respond`, `context_closed`, `port_peer`, `sender`, `browser_tab`, `window_info`, `open_url`, `open_window`, `close_window`, `resolve`, `background_started`
- **Tests:** `content_script_message_round_trip`, `storage_is_kept_and_wallet_pages_cannot_read_it`, `windows_open_answer_and_close`, `unanswered_messages_resolve_empty_and_missing_receivers_fail`, `serves_only_extension_files`, `native_host_lookup_and_messages`, `shim_and_bridge_are_valid_javascript`
