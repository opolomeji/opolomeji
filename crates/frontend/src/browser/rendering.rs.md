# `crates/frontend/src/browser/rendering.rs`

Software/off-screen frame buffer (`BrowserFrame`) converting BGRA pixel buffers to RGBA textures for `egui`.

## Module Documentation

Off-screen rendering buffer abstractions and egui texture upload management.

## File Details

- **Lines:** 150
- **Size:** 4566 bytes

- **Structs:** `BrowserTextureManager`
- **Enums:** `BrowserFrame`
- **Functions & Methods:** `new_software`, `width`, `height`, `timestamp`, `to_color_image`, `new`, `update_frame`, `get_texture`, `remove_tab`, `clear`
