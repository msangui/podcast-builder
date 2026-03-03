# DEV_GUIDE.md

## Prereqs
Node LTS, Python 3.11+, Docker, ffmpeg.

## Setup
docker compose up -d
Install web/api/worker dependencies.

## Run
Start API, Worker, Web.

## Test
pytest (api + worker)
npm test (web)

## Lint
npm run lint
ruff / black (python)

## Common Fixes
Check Temporal connection.
Verify env vars.
Ensure ffmpeg installed.
