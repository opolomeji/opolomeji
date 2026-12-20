# `crates/backend/src/gh_cli.rs`

GitHub CLI (`gh`) discovery and automatic installation helper (326 lines).

## Contents

- **`GhCli` struct:** Records `path`, `version`, and `installed_by`.
- **Behavior:** Locates an existing `gh` binary (`find_gh`), or installs it via Homebrew/winget, or downloads the official GitHub release archive verified by SHA-256 checksum into `~/.alcatrace/bin` without admin rights.
- **Functions:** `check`, `ensure`, `run`, `install_release`, `checksum_for`, `asset_name`, `private_bin_dir`.
- **Tests:** `picks_the_release_asset_for_each_platform`, `reads_checksums`, `finds_an_installed_gh`.
