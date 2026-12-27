# Transfer: Local to Server

> Updated: 2026-12-27 12:00:00 | Scope: Reusable playbook

Back to [transfer/index.md](./index.md).

## Prerequisites

- SSH access to the target server.
- Required runtime installed on target (see [install/index.md](../install/index.md)).
- Target `.env` secrets prepared externally (never stored in `docs/`).

## Target / OS

- **Source:** Local project directory
- **Destination:** `<server>:<path>` (e.g., `/www/wwwroot/live/<project>` or `/opt/apps/<app>`)
- **Staging:** Root `temp/` (gitignored) if packaging archives locally

## Steps

1. Prepare target directory and verify ownership/group permissions (see [services.md](../install/services.md)).
2. Exclude `node_modules`, `.git`, build caches, and local `.env` when syncing or archiving.
3. Transfer files via `rsync`/`scp` (stage tarballs in `temp/` if needed):
   ```bash
   rsync -avz --exclude='.git' --exclude='node_modules' --exclude='.env' ./ <server>:<TARGET_PATH>/
   ```
4. Configure `.env` on the server from vault/password manager.
5. Install dependencies, build, run migrations, and restart service/container.
   *(On aaPanel servers, run Node/npm commands as `www` — see [aapanel.md](../resources/software/aapanel.md).)*
6. Update Nginx site config and reload (`sudo nginx -t && sudo systemctl reload nginx`) if hosting a new domain.
7. Clean up any temporary files left in `temp/`.

## Verification

```bash
# Check service/container state and endpoint response
curl -I https://<DOMAIN>
```

## Rollback

1. Stop the new release or switch back to the previous directory/container tag.
2. Restore the previous database dump (see [backup/database.md](../backup/database.md)) if schema changed.
3. Reload Nginx / restart the service and verify health.
