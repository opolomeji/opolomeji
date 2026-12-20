# `crates/frontend/src/browser/input.rs`

Input translation utilities (`CoordinateConverter`, `egui_key_to_virtual_key_code`) mapping `egui` pointer and keyboard events to browser/CEF events.

## Module Documentation

Input translation and coordinate conversion from egui to Chromium / CEF.

## File Details

- **Lines:** 188
- **Size:** 5256 bytes

- **Structs:** `KeyModifiers`, `CoordinateConverter`
- **Enums:** `MouseButton`, `BrowserInputEvent`
- **Functions & Methods:** `from`, `new`, `to_normalized`, `to_browser_coords`, `contains`, `egui_key_to_virtual_key_code`
