# `crates/frontend/src/browser/chrome_ext.rs`

Chrome and Firefox WebExtension installer and runtime injector (`ChromeExtensionStore`, `InstallSource`) supporting content scripts, CSS, and `chrome.*` storage/runtime shims.

## Module Documentation

Chrome and Firefox extensions for the in-IDE browser.

Installs WebExtensions built for Chrome (from the Chrome Web Store, a `.crx` or `.zip`) or
Firefox (from addons.mozilla.org or an `.xpi`), or an unpacked folder, into
`~/.alcatrace/extensions/<id>`. The browser
runs their **content scripts** (and CSS) on matching pages, with a small `chrome.*` layer:
`runtime` (id, getManifest, getURL, messaging stubs), `storage` (local/sync/session, kept per
site), and `i18n`. Background service workers, popups and privileged APIs are not run: the

## File Details

- **Lines:** 1069
- **Size:** 46266 bytes

- **Structs:** `ContentScript`, `ChromeExtension`, `RegistryEntry`, `ChromeExtensionStore`, `Injection`
- **Enums:** `InstallSource`
- **Functions & Methods:** `default_dir`, `load`, `save`, `add`, `set_enabled`, `uninstall`, `fill_tokens`, `injections`, `early_script`, `install`, `parse_store_id`, `parse_amo_addon`, `http_bytes`, `download_xpi`, `gecko_id`, `download_crx`, `zip_payload`, `unzip`, `copy_dir`, `manifest_root`, `id_from_bytes`, `id_from_key`, `read_manifest`, `read_messages`, `localize`, `strings`, `read_extension`, `is_wallet`, `applies_to`, `scripts_for_url`
- **Tests:** `match_patterns`, `store_ids_and_crx_headers`, `installs_from_folder_zip_and_crx_and_injects`, `shim_is_valid_javascript`, `wallet_plugin_runs_at_page_start`
