# `docker/entrypoint.sh`

Container entrypoint script (93 lines, `bash` with `set -euo pipefail`) for the Ọpọlọ Méjì Docker image.

## Supported Modes

- `novnc` (default): Starts `Xvfb` virtual display and noVNC web viewer on `NOVNC_PORT`.
- `x11`: Connects to host X server via `DISPLAY`.
- `backend`: Runs headless backend server on `0.0.0.0:${PORT}` (requires `ALCATRACE_TOKEN`).
- `frontend`: Runs GUI client targeting a remote backend (`BACKEND_HOST`, `PORT`) over noVNC.
- `shell`: Opens an interactive shell; any other command is executed directly.
