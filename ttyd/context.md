# Project context: ttyd browser terminal

Last updated: 2026-12-06

## What this is

A disposable, browser-accessible Linux terminal for local testing. It runs
[ttyd](https://github.com/tsl0922/ttyd) in Docker on top of the upstream
`tsl0922/ttyd` image, exposes it at <http://localhost:10000>, and lets you
install and test software inside the container. The container is meant to be
thrown away: delete the image and rebuild to get a clean machine.

This directory lives inside the larger `Sites` repository
(`github.com/YASHxK1/Sites`), but it is developed on the
`ttyd-local-docker` branch. `main` is intentionally left untouched.

## Why it exists

- Temporary sandbox for testing software without polluting the host.
- No persistence required: everything lives in the container layer.
- Local-only. Not intended for production or public deployment.

## How it works

- Base image: `tsl0922/ttyd:latest` (Ubuntu 24.04 based).
- `ttyd` serves an xterm.js web terminal and runs `bash` as a writable session
  (`-W`).
- Listens on `0.0.0.0:10000`; Docker Compose maps host port `10000` to container
  port `10000`.
- HTTP Basic Auth is required before the shell is reachable.
- Runs as unprivileged user `terminal` (UID/GID `10001`), home
  `/home/terminal`.
- Passwordless `sudo` is available for `terminal`, so packages can be installed
  at runtime. Those changes are lost on reset.

## Login

| Field | Value |
| --- | --- |
| URL | <http://localhost:10000> |
| Username | `admin` |
| Password | `localdev` |

The credential is baked into the image on purpose:
`-c "${TTYD_CREDENTIAL:-admin:localdev}"`. Setting the `TTYD_CREDENTIAL`
environment variable to `user:pass` overrides it at runtime.

## Files

| File | Purpose |
| --- | --- |
| `Dockerfile` | Builds the image: ttyd base, `tmux`, `curl`, `node`, `npm`, unprivileged user, hardcoded local login. |
| `docker-compose.yml` | Builds `sites-ttyd` from `..` (repo root) and publishes port `10000`. |
| `RESTART.md` | Short guide to reset the container/image from scratch. |
| `README.md` | Original Render deployment notes plus local run instructions. |
| `render.yaml` | Legacy Render blueprint (see deployment notes below). |
| `.gitignore` | Ignores `.env`. |
| `.env` | Local-only file, ignored by Git, not used by Compose anymore. |

## Run

From this directory:

```bash
docker compose up -d --build
```

From the repository root:

```bash
docker compose -f ttyd/docker-compose.yml up -d --build
```

Useful commands:

```bash
docker compose ps
docker compose logs -f
docker compose down
```

## Reset from scratch

Wipes anything installed or created inside the container:

```bash
docker compose down
docker image rm sites-ttyd
docker compose up -d --build
```

See `RESTART.md` for the one-liner and recovery steps.

## Included tools

- `bash` — interactive shell.
- `tmux` 3.4
- `curl` 8.5.0
- `node` 18.19.1 / `npm` 9.2.0 (Ubuntu 24.04 packages)
- `sudo` — passwordless (`NOPASSWD:ALL`) for the `terminal` user.

## Configuration

| Variable | Default | Meaning |
| --- | --- | --- |
| `TTYD_CREDENTIAL` | `admin:localdev` | Basic Auth credential in `username:password` form. |
| `PORT` | `10000` | Port ttyd binds to inside the container. |

## Persistence

There are no volumes. The container filesystem is ephemeral:

- Files created in `/home/terminal` are lost when the container is removed or
  the image is rebuilt.
- Packages installed at runtime do not survive a reset.
- Only changes baked into the `Dockerfile` are reproducible.

## Security notes

- The default credential is stored in the image config in plain text (visible
  with `docker inspect sites-ttyd`). This is acceptable for local use only.
- Do not push the image to a registry or deploy it publicly without overriding
  `TTYD_CREDENTIAL`.
- ttyd logs the credential as Base64, which is trivially decodable. Do not share
  raw logs or screenshots publicly.
- Compose currently publishes on all interfaces (`0.0.0.0:10000`). For stricter
  local-only access, change the mapping to `"127.0.0.1:10000:10000"`.
- `sudo` is passwordless for `terminal`: anyone who can log in to the web
  terminal has root inside the container.
- `.env` is ignored and was never committed; keep it that way (never
  `git add -f` it).

## Render deployment (legacy)

`render.yaml` describes the original Render web service. If this branch were
deployed, the image would fall back to `admin:localdev` unless
`TTYD_CREDENTIAL` is set in the Render environment. This project is local-only,
so deployment is not recommended.

## Git state

- Branch: `ttyd-local-docker`, tracking `origin/ttyd-local-docker`.
- Commits:
  - `de9e5e9` — Add local Compose setup and baked-in ttyd login
  - `8f50c8a` — Add curl and Node.js tooling to the image
- `main` remains at `2d9ed9b` and is not modified.
