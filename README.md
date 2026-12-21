# Ọpọlọ Méjì

Two brains, one codebase.

This repository hosts the [releases](https://github.com/opolomeji/opolomeji/releases) of Ọpọlọ Méjì. The source is developed in a separate repository. You can also download from the [website](https://opolomeji.github.io/#download).

## Install

macOS and Linux:

```sh
curl -fsSL https://opolomeji.github.io/install.sh | sh
```

The installer downloads the build for your system from the latest release and checks its SHA-256. It then installs the app:

- **macOS:** `Ọpọlọ Méjì.app` goes in `/Applications` (or `~/Applications` if `/Applications` is not writable). An `opolo-meji` command that opens it goes in `~/.local/bin`.
- **Linux:** the `opolo-meji` executable goes in `~/.local/bin`.

If `~/.local/bin` is not on your `PATH`, the installer prints the line to add to your shell profile.

To change what it does, set these environment variables:

| Variable            | Default         | Effect                                |
| ------------------- | --------------- | ------------------------------------- |
| `OPOLOMEJI_VERSION` | `latest`        | Release tag to install, e.g. `v0.1.0` |
| `OPOLOMEJI_BIN_DIR` | `~/.local/bin`  | Where executables go                  |
| `OPOLOMEJI_APP_DIR` | `/Applications` | macOS only: where the `.app` goes     |

```sh
curl -fsSL https://opolomeji.github.io/install.sh | OPOLOMEJI_VERSION=v0.1.0 sh
```

Windows: download `OpoloMeji-win-x64.zip` from the [latest release](https://github.com/opolomeji/opolomeji/releases/latest), unzip it, and run `opolo-meji.exe`.

To update, run the install command again. It replaces the installed version.

## Run

On macOS, open **Ọpọlọ Méjì** from Applications or Launchpad. On macOS or Linux, you can also start it from a terminal:

```sh
opolo-meji
```

On Windows, run `opolo-meji.exe`.

## Uninstall

```sh
rm -rf "/Applications/Ọpọlọ Méjì.app" "$HOME/Applications/Ọpọlọ Méjì.app"   # macOS
rm -f ~/.local/bin/opolo-meji                                              # macOS and Linux
```

On Windows, delete the folder you unzipped.

## Builds

| System               | File                           |
| -------------------- | ------------------------------ |
| macOS, Apple silicon | `opolomeji-macos-arm64.tar.gz` |
| macOS, Intel         | `opolomeji-macos-x64.tar.gz`   |
| Linux x64            | `opolomeji-linux-x64.tar.gz`   |
| Linux arm64          | `opolomeji-linux-arm64.tar.gz` |
| Windows x64          | `OpoloMeji-win-x64.zip`        |

Each file has a `.sha256` file next to it. To check a download by hand:

```sh
shasum -a 256 -c opolomeji-macos-arm64.tar.gz.sha256   # macOS
sha256sum -c opolomeji-linux-x64.tar.gz.sha256         # Linux
```

## Publishing a release

Releases are built automatically. The [Fetch release](.github/workflows/fetch-release.yml) workflow runs every hour. It takes the newest tagged build from the source repository and publishes it here as a release. To publish a specific tag now:

```sh
gh workflow run fetch-release.yml -R opolomeji/opolomeji -f tag=v0.1.0
gh run watch -R opolomeji/opolomeji
```

To replace the files of a release that already exists, add `-f overwrite=true`.
