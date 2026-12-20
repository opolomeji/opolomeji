# `crates/frontend/src/browser/extensions.rs`

Browser extension manifest parser and permission manager (`ExtensionManager`, `ExtensionPermission`).

## Module Documentation

WebExtension (Manifest V3) subsystem with strict sandbox permission boundaries.

## File Details

- **Lines:** 184
- **Size:** 6297 bytes

- **Structs:** `ManifestV3`, `BackgroundScript`, `ContentScriptEntry`, `InstalledExtension`, `ExtensionManager`
- **Enums:** `ExtensionPermission`
- **Functions & Methods:** `from_str_manifest`, `label`, `new`, `load_unpacked`, `list`, `grant_permission`, `revoke_permission`, `set_enabled`, `unsupported_apis`
