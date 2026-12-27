# Software Notes: aaPanel

> Updated: 2026-12-27 12:00:00 | Scope: Initial notes from Trilium

Back to [software/index.md](./index.md).

- **Panel Info:** Retrieve the current panel URL / entrance path on the server via `sudo bt default` (never paste the entrance path or password into `docs/`).
- **Quirks / Gotchas:**
  - **Immutable `.user.ini`:** `chgrp -R` / `chmod -R` fails on `.user.ini` inside web roots and stops `&&` chains. Prune it with `find "$p" -name .user.ini -prune -o ...` (see [services.md](../../install/services.md)).
  - **Separate firewall:** aaPanel manages its own firewall (`ipsets`); open ports in **Security → Firewall** inside aaPanel in addition to UFW / cloud NSG.
  - **Node/npm cache ownership:** Global npm cache `/www/server/nodejs/cache` can become root-owned, causing `EACCES` when building apps as `creator`.

## Fix Node/npm Cache for `www`

```bash
sudo -u www sh -c 'echo "cache=/home/www/.npm" > /home/www/.npmrc && mkdir -p /home/www/.npm'
```

Run Node/npm/npx commands inside site directories as `www` (`-H` loads `/home/www/.npmrc`):

```bash
cd /www/wwwroot/live/<project>
sudo -n -u www -H env "PATH=$PATH" npm ci
sudo -n -u www -H env "PATH=$PATH" npm run build
```
