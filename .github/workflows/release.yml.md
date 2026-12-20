# `.github/workflows/release.yml`

GitHub Actions release workflow (`Release`) that builds `golem-ide` (Ọpọlọ Méjì) for macOS, Linux, and Windows, packages it as `opolo-meji`, and publishes release artifacts to `opolomeji/opolomeji`.

## Triggers

- `push` to tags matching `v*` (builds and publishes a release)
- `pull_request` modifying `.github/workflows/release.yml` (build only)
- `workflow_dispatch` (manual build only; outputs kept as run artifacts)

## Key Configuration

- Uses `OPOLOMEJI_RELEASE_TOKEN` secret to publish tagged builds to `opolomeji/opolomeji` with fixed asset filenames expected by the website and `install.sh`.
- 179 lines defining the cross-platform build matrix and release upload steps.
