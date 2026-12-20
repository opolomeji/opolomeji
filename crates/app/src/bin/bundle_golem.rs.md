# `crates/app/src/bin/bundle_golem.rs`

macOS `.app` bundler utility (77 lines) for packaging `golem-ide.app` with embedded Chromium Embedded Framework (CEF).

## Behavior

- On non-macOS platforms, exits with an error message.
- On macOS, uses `cef::build_util::mac::bundle` to assemble `golem-ide.app/Contents/MacOS/golem-ide`, `Chromium Embedded Framework.framework`, and `golem-ide Helper{, (GPU), (Renderer), (Plugin), (Alerts)}.app` bundles.
