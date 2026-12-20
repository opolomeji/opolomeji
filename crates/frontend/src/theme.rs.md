# `crates/frontend/src/theme.rs`

IDE color `Theme` and `Palette` system (including the Ọpọlọ Méjì brand palette, light/dark polarity adaptation, and font loading).

## File Details

- **Lines:** 467
- **Size:** 21287 bytes

- **Structs:** `Theme`, `Palette`
- **Functions & Methods:** `is_dark`, `brightness`, `darken_to`, `text_boost`, `palette`, `set_palette`, `palette_for`, `shade`, `shade_alpha`, `shade_in`, `BG_APP`, `BG_SIDEBAR`, `BG_ACTIVITY`, `BG_HEADER`, `BG_EDITOR`, `BG_TERMINAL`, `BG_STATUS_BAR`, `BG_TAB_ACTIVE`, `BG_TAB_INACTIVE`, `is_brand`, `ACCENT`, `ACCENT_HOVER`, `ON_ACCENT`, `SELECTION`, `text_on`, `BORDER`, `SPLITTER`, `TEXT_PRIMARY`, `TEXT_MUTED`, `TEXT_WHITE`
- **Tests:** `the_fonts_draw_the_apps_name`, `the_fonts_draw_every_language`, `chinese_is_drawn_not_boxed`, `the_brand_palette_is_oru_and_efun`, `the_default_palette_keeps_every_grey`, `a_light_palette_flips_greys`, `light_themes_get_dark_enough_text`
