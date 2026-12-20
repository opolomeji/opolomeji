# `crates/app/resources/make-icons.sh`

Shell script (31 lines) that regenerates macOS app icons from `crates/frontend/assets/app-icon/icon-512.png`.

## Outputs

- `crates/frontend/assets/app-icon/icon-macos-1024.png` (1024×1024 padded Dock icon following Apple's 824px grid)
- `crates/app/resources/mac/golem-ide.icns` (macOS `.app` bundle icon via `rsvg-convert` and `iconutil`)
