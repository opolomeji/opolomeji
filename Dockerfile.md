# `Dockerfile`

Multi-stage Docker image definition (103 lines) for running Ọpọlọ Méjì (`golem-ide`) in a Linux container across `amd64` and `arm64`.

## Stages & Features

- **Builder stage (`rust:1.99-bookworm`):** Installs system build dependencies over HTTPS and compiles the workspace binaries.
- **Runtime stage:** Packages the compiled IDE with Xvfb, noVNC, Chromium (via `docker/chromium-no-sandbox.sh`), and `docker/entrypoint.sh` supporting `novnc`, `x11`, `backend`, `frontend`, and `shell` modes.
