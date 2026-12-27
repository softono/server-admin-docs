# Awesome Docker Apps — Local Clone Workflow

> Updated: 2026-12-27 12:00:00 | Scope: Standard workflow

Back to [awesome-docker/index.md](./index.md).

Source repo cloned locally at `./awesome-docker-apps/` (gitignored; `https://github.com/softono/awesome-docker-apps`).

## Prerequisites

- Local `./awesome-docker-apps/` clone (`git clone --depth 1 https://github.com/softono/awesome-docker-apps.git awesome-docker-apps`).
- Docker Engine and Docker Compose v2 on the target server (see [install/docker.md](../install/docker.md)).
- SSH/`scp` or `rsync` access to the target server.

## Target / OS

- **Server / Role:** Linux server with Docker Compose v2 (check [inventory.md](../resources/inventory.md)).
- **Install Root:** `/opt/apps/<app>` or `/www/wwwroot/app/<app>` (`[NEEDS VERIFICATION]` per server).

## Steps

1. Search the local catalog (optionally refresh first with `git -C awesome-docker-apps pull`):
   ```powershell
   Select-String -Path awesome-docker-apps\README.md -Pattern "<query>"
   ```
   *(Bash: `grep -i "<query>" awesome-docker-apps/README.md`)*
2. Inspect `awesome-docker-apps/<app>/README.md`, `compose.yml`, `.env.example`, and any paths listed under `## Included Files`.
3. Copy only that app's required files to the server (never copy a local `.env`):
   ```bash
   ssh <server> "mkdir -p /opt/apps/<app>"
   scp -r awesome-docker-apps/<app>/compose.yml awesome-docker-apps/<app>/.env.example <server>:/opt/apps/<app>/
   # Also copy any extra files/folders listed under "## Included Files"
   ```
   *(Fallback if local clone is missing: fetch files from `https://raw.githubusercontent.com/softono/awesome-docker-apps/main/<app>/<path>`.)*
4. On the server, create `.env` from `.env.example` (copy and run `awesome-docker-apps/scripts/setup.sh` or `setup.ps1` if using `generate_random_key:(alnum|hex|base64)|<length>` placeholders—it skips an existing `.env`—or edit manually). Never store `.env` values in `docs/`.
5. Start the stack:
   ```bash
   cd /opt/apps/<app> && docker compose up -d
   ```
6. Update [awesome-docker/index.md](./index.md), [ports-and-domains.md](../resources/ports-and-domains.md), and [env-keys.md](../resources/env-keys.md). Create `docs/awesome-docker/<app>.md` **only** if local overrides differ from upstream.

## Verification

```bash
cd /opt/apps/<app>
docker compose ps
docker compose logs --tail=50
```

## Rollback

```bash
cd /opt/apps/<app>
docker compose down          # keeps named volumes/data
```

Remove `/opt/apps/<app>` and volumes only after confirming backup/data disposal, then remove the entries from `awesome-docker/index.md`, `resources/ports-and-domains.md`, and `resources/env-keys.md`.
