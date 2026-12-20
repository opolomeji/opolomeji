# `docker/chromium-no-sandbox.sh`

POSIX shell wrapper (4 lines) used as `CHROME_PATH` inside Docker containers.

## Behavior

Executes `/usr/bin/chromium --no-sandbox --disable-dev-shm-usage "$@"` so the IDE's headless browser engine can run in container runtimes that block Chromium's kernel sandbox.
