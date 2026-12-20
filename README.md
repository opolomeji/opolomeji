# Ọpọlọ Méjì

Two brains, one codebase.

This repository hosts the [releases](https://github.com/opolomeji/opolomeji/releases) of Ọpọlọ Méjì. Download from the [website](https://opolomeji.github.io/#download), or install on macOS and Linux with:

```sh
curl -fsSL https://opolomeji.github.io/install.sh | sh
```

Releases are built automatically; the source is developed in a separate repository. The [Fetch release](.github/workflows/fetch-release.yml) workflow pulls each tagged build from there and publishes it here.


```bash
gh workflow run fetch-release.yml -R opolomeji/opolomeji -f tag=v0.1.0
gh run watch -R opolomeji/opolomeji
```



[text](README.md.md)

Primary repository README (326 lines) for **Ọpọlọ Méjì** (`alcatrace`), a native pure-Rust desktop IDE inspired by VS Code.

## Contents

- Project introduction, features, and screenshots (`images/screens.jpg`).
- **Architecture Overview:** Cargo workspace diagram (`crates/core`, `crates/backend`, `crates/frontend`, `crates/app`).
- Build, run, Docker, and development instructions.
