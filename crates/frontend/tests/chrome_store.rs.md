# `crates/frontend/tests/chrome_store.rs`

Ignored network tests installing Dark Reader from the Chrome Web Store and Firefox Add-ons.

## Module Documentation

Installs a real extension (Dark Reader) from the Chrome Web Store. Needs the network, so it
only runs when asked: `cargo test -p alcatrace-frontend --test chrome_store -- --ignored`.

## File Details

- **Lines:** 39
- **Size:** 1812 bytes

- **Functions & Methods:** `installs_dark_reader_from_the_web_store`, `installs_dark_reader_from_firefox_addons`
