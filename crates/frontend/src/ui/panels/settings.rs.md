# `crates/frontend/src/ui/panels/settings.rs`

The Settings side panel: a searchable list of settings in sections
(Appearance, Language, Editor, AI, Extensions, About), each a card with a title, a
short explanation and its control. Settings that can't be changed yet are
shown as fixed values, never as controls that do nothing.

## File Details

- **Lines:** 635
- **Size:** 23548 bytes

- **Structs:** `SettingsData`, `SettingsPanel`, `Setting`
- **Enums:** `SettingsAction`
- **Functions & Methods:** `CARD_BG`, `CARD_BG_HOVER`, `CARD_BORDER`, `CHIP_BG`, `new`, `matches`, `show`, `language_list`, `section`, `card`, `group_label`, `theme_row`, `fixed`, `value`, `pill_button`, `link`, `render`, `search_filters_settings`
- **Tests:** `search_filters_settings`
