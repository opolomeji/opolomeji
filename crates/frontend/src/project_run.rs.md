# `crates/frontend/src/project_run.rs`

Project runner and process manager for detecting and executing build/dev/run commands in the open workspace.

## Module Documentation

For projects that are neither a website nor an HTTP API (CLIs, libraries,
desktop and mobile apps, smart contracts, notebooks, workers...): what the
project is, and the commands it can be built, run and tested with.

## File Details

- **Lines:** 715
- **Size:** 24556 bytes

- **Structs:** `RunCommand`
- **Functions & Methods:** `read`, `exists`, `has_ext`, `stems`, `subdirs`, `any_of`, `describe`, `commands`, `dir`, `cmds`, `rust_cli_with_bins_and_examples`, `node_scripts_use_the_lockfiles_package_manager`, `python_ml_and_contracts_and_flutter`, `empty_folder_has_no_commands`
- **Tests:** `rust_cli_with_bins_and_examples`, `node_scripts_use_the_lockfiles_package_manager`, `python_ml_and_contracts_and_flutter`, `empty_folder_has_no_commands`
