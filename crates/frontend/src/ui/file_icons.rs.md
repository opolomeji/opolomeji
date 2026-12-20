# `crates/frontend/src/ui/file_icons.rs`

File and folder icons for the explorer.

Files get their language's logo (Docker, Bash, Rust, Python, ...) from the SVGs in
`assets/icons/lang/` (Simple Icons, CC0). File kinds without a logo, such as images,
archives or plain text, get a Phosphor glyph instead.

## File Details

- **Lines:** 357
- **Size:** 19254 bytes

- **Enums:** `FileIcon`
- **Functions & Methods:** `folder_glyph`, `logo`, `slug_for_name`, `slug_for_ext`, `glyph_for`, `brand_logo`, `file_icon`, `slug_of`, `every_logo_slug_has_an_svg`, `every_mapped_slug_has_a_logo`, `picks_expected_icons`
- **Tests:** `every_logo_slug_has_an_svg`, `every_mapped_slug_has_a_logo`, `picks_expected_icons`
