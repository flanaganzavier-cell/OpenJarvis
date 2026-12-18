# Sandbox / development environment notes

The Base44 sandbox runs this repo through `docker-compose.base44.yml` (project
name `openjarvis`). Everything below is about running the app there, not about
the product itself.

```
docker compose -f docker-compose.base44.yml up -d
docker compose -f docker-compose.base44.yml ps
docker compose -f docker-compose.base44.yml logs -f app
```

## How it is wired

- **`app`** is the only service on a host port (`3000`, the preview). It runs two
  processes from the bind-mounted checkout: `jarvis serve` on `127.0.0.1:8000`
  and the Vite dev server for `frontend/` on `0.0.0.0:3000`. Vite proxies
  `/v1`, `/api` and `/health` to the API, so the browser stays single-origin and
  no CORS setup is involved.
- The API **must** stay on loopback: `check_bind_safety` in
  `src/openjarvis/server/auth_middleware.py` exits when the bind address is not a
  loopback address and `OPENJARVIS_API_KEY` is unset. Do not bind `0.0.0.0` and
  do not set a key to work around it — the two-process-in-one-container shape is
  the same one `jarvis gui` uses.
- **`ollama`** is the inference engine (`OLLAMA_HOST=http://ollama:11434` is
  passed to the app). **`models`** is a one-shot job that pulls
  `OPENJARVIS_MODEL` (default `qwen3:0.6b`) into the `ollama-models` volume
  before the app starts; change that variable to use a different starter model.
- Runtime state (config, sqlite DBs, credentials) lives in the
  `openjarvis-home` volume mounted at `OPENJARVIS_HOME=/data/openjarvis`.
  Python deps (`/app/.venv`), the uv cache and `frontend/node_modules` are named
  volumes too, so they survive container recreation.

## First boot is slow

The `app` command installs `git` + `python3`, installs `uv`, runs
`uv sync --frozen --extra server --python 3.11`, and runs `npm install`. On a
cold sandbox that is several minutes, and the model pull adds ~500 MB. The
service has a 900s health start period for this reason.

`frontend/.npmrc` sets `engine-strict=true` and `package.json` pins
`npm >= 11.19.0`; the image's npm is older, so the sandbox passes
`npm_config_engine_strict=false` (this only relaxes the version check, not
`strict-allow-scripts` behaviour the lockfile already accounts for).

## Verifying

```
curl -s localhost:3000/ | head -5              # Vite dev HTML (serves /@vite/client)
curl -s localhost:3000/health                  # {"status":"ok"} — fails 503 if the engine is down
curl -s localhost:3000/v1/info                 # model / agent / engine actually in use
curl -s localhost:3000/v1/models | head -c 300 # reachable model ids
```

`/health` returns 503 when the engine is unhealthy, so it is a real readiness
probe (used by the compose healthcheck together with a request to `/`).

## Tests and lint (run inside the container)

```
docker compose -f docker-compose.base44.yml exec -T app sh -lc 'cd /app && uv run pytest tests/ -q -m "not live and not cloud and not hub"'
docker compose -f docker-compose.base44.yml exec -T app sh -lc 'cd /app && uv run ruff check src/ tests/'
docker compose -f docker-compose.base44.yml exec -T app sh -lc 'cd /app/frontend && npm test'
```

`make build` (the Rust extension via maturin) is not part of the sandbox setup:
`openjarvis-rust` lives in the optional `desktop-native` dependency group.
