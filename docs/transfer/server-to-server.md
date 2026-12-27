# Transfer: Server to Server

> Updated: 2026-12-27 12:00:00 | Scope: Reusable playbook

Back to [transfer/index.md](./index.md).

## Prerequisites

- SSH access to both source and destination servers.
- Matching runtime/Docker versions on the destination server.
- Enough disk space on destination and local `temp/` (if relaying via local machine).

## Target / OS

- **Source:** `<old-server>:<path>`
- **Destination:** `<new-server>:<path>`
- **Staging:** Root `temp/` (gitignored) for downloaded archives/dumps when direct server-to-server transfer isn't available

## Steps

1. Dump databases using [backup/database.md](../backup/database.md) and archive Docker named volumes using [backup/docker-volume.md](../backup/docker-volume.md).
2. Transfer app files (excluding caches and adjusting permissions) and archives directly via `rsync`/`scp`, or relay through local `temp/`.
3. On the new server, configure `.env` from secure storage, create any required external Docker networks, restore DB dumps and Docker volumes, and start services.
4. Copy/update Nginx server block and TLS certificates, then run `sudo nginx -t && sudo systemctl reload nginx`.
5. Update DNS records to point to the new server once smoke tests pass.
6. Remove downloaded dumps/archives from `temp/` and update [inventory.md](../resources/inventory.md) / [ports-and-domains.md](../resources/ports-and-domains.md).

## Verification

- Compare service/container status, logs, mounted volumes, and HTTP response against the old server.
- Keep the old server stopped (not deleted) until DNS propagation and live checks succeed.

## Rollback

1. Point DNS back to the old server and start the old services/containers.
2. Remove partial state from the new server only after confirming rollback health.
