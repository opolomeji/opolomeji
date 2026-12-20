# `crates/app/src/lib.rs`

Main application library module (335 lines) that boots the desktop IDE.

## Contents

- **macOS integration helpers:** `set_macos_app_name`, `set_macos_dock_name`, `free_cmd_h_from_app_menu`, `relaunch_in_app_bundle`, and `app_bundle_plist` for proper app naming, Dock icon, and menu shortcuts when launched from `cargo` or a bundle.
- **Entrypoint:** `run_app()` initializes tracing, backend/frontend wiring, and launches the `eframe` native window.
- **Tests:** `the_app_bundle_names_the_app`, `naming_the_app_in_the_dock_is_safe`, `test_set_macos_app_name`.
