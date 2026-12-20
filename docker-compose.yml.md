# `docker-compose.yml`

Docker Compose configuration (71 lines) for running Ọpọlọ Méjì in containerized modes.

## Services & Profiles

- **`ide` (default):** Runs `novnc` mode exposing port `6080` on `127.0.0.1` (`http://localhost:6080`), mounting `./workspace` with `shm_size: "1gb"` for Chromium and `egui`.
- **`ide-x11` (`--profile x11`):** Draws directly on the host X11 server on Linux.
- **`split` (`--profile split`):** Runs `backend` and `frontend` in separate containers authenticated via `ALCATRACE_TOKEN`.
