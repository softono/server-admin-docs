# Server Admin Knowledge Base (`docs/`)

Simple, modular Markdown knowledge folder for managing servers, installing software, hosting websites, deploying Docker apps, running on-demand backups, and transferring projects.

Copy-ready doc skeletons for adding new docs live in [`references/templates.md`](./references/templates.md).

## Core Rules

1. **Read progressively:** Start here (`AGENTS.md`) → target folder's `index.md` → only the specific file(s) needed. Do not bulk-read `docs/`.
2. **Live state wins:** Verify OS, versions, paths, services, and ports on the live server when access is available. Replace stale info in place; flag unchecked or assumed details with `[NEEDS VERIFICATION]`.
3. **No secrets or real credentials:** Never write passwords, private keys, API tokens, real `.env` values, or personal emails/IPs into `docs/`. Use placeholders (`<PASSWORD>`, `<SERVER_IP>`, `<DOMAIN>`) and record variable **names** and storage locations only.
4. **Required doc sections:**
   - `docs/install/`, `docs/awesome-docker/workflow.md`, `docs/transfer/`: **Prerequisites**, **Target/OS**, **Steps**, **Verification**, **Rollback**.
   - `docs/backup/`: scope, destination, backup commands, verification, **Restore**.
   - `docs/issues/`: **Symptom → Root Cause → Fix → Prevention**.
5. **Keep it concise & flat:** Short, scannable files (~150–200 lines max). Use flat files inside `docs/install/`. Every folder under `docs/` has an `index.md` listing its direct entries.
6. **Keep templates separate from notes:** Put reusable configs, starter scripts, and doc skeletons in `docs/templates/`, never in `docs/resources/`.
7. **Ad-hoc notes go in `docs/resources/`:** Save miscellaneous tips, commands, quirks, or random knowledge that does not fit another folder under `docs/resources/`.

## Folder Guide

| Folder | What Lives Here | How to Use It |
| :--- | :--- | :--- |
| [docs/install/](./docs/install/index.md) | Flat setup guides for core server software & runtimes (`vm`, `nginx`, `docker`, `nodejs`, `services`, `database`). | Read before installing or configuring host software. Add a new flat `<software>.md` when standardizing a new runtime/tool. |
| [docs/awesome-docker/](./docs/awesome-docker/index.md) | Deployed app registry (`index.md`), local-clone `workflow.md`, and overrides-only `<app>.md`. | **Only read `docs/awesome-docker/index.md` when the user asks to install a Docker app or you need Docker app information.** Add `<app>.md` only when local config differs from upstream. |
| [docs/backup/](./docs/backup/index.md) | On-demand backup, dump/snapshot, and restore guides (e.g., `database.md`, `docker-volume.md`). No schedules or retention policies. | Read when the user asks to back up or restore data. Add `<target>.md` for any new service with custom dump/restore steps. |
| [docs/transfer/](./docs/transfer/index.md) | Reusable `local-to-server.md` and `server-to-server.md` playbooks, plus per-project specs in `projects/`. | Read before migrating an app or website. Add `projects/<project-name>.md` when a project needs custom paths, env keys, DB, or cutover steps. |
| [docs/issues/](./docs/issues/index.md) | Troubleshooting guides and incident logs (`Symptom → Root Cause → Fix → Prevention`). | Check first when debugging a familiar error. Add `<slug>.md` after resolving a non-obvious or recurring failure. |
| [docs/resources/](./docs/resources/index.md) | `inventory.md`, `ports-and-domains.md`, `env-keys.md`, `software/<name>.md` quirks, `tasks/<name>.md` context, and ad-hoc notes. | Look up server roles, port/domain mappings, env key names, and platform gotchas (e.g., OCI, aaPanel). Save random/misc notes here — never templates. |
| [docs/decisions/](./docs/decisions/index.md) | Numbered infrastructure ADRs (`0001-<slug>.md`). | Read to understand why a tool/architecture was chosen. Add the next numbered file for significant infra choices and trade-offs. |
| [docs/templates/](./docs/templates/index.md) | Secret-free reusable configs and starter scripts (e.g., `nginx/reverse-proxy.conf`). | Reuse referenced configs (replacing placeholders) when running guides. |
| `temp/` *(gitignored)* | Temporary downloads, archives, and transfer staging (only `temp/.gitkeep` is tracked). | Stage files here during local/server transfers. Never move dumps or `.env` files into `docs/`, and clean up `temp/` after the transfer finishes. |
| `awesome-docker-apps/` *(gitignored)* | Local clone of `softono/awesome-docker-apps`. | Used only via [docs/awesome-docker/workflow.md](./docs/awesome-docker/workflow.md) when deploying or researching Docker apps. |

## How to Use Existing Knowledge

1. Match the user's task to the right folder in the **Folder Guide** above.
2. Open that folder's `index.md` (and any subfolder `index.md`, such as `resources/software/index.md` or `transfer/projects/index.md`) to find the exact doc.
3. Read only the relevant file(s). Replace `<PLACEHOLDER>` values carefully and confirm anything marked `[NEEDS VERIFICATION]` against the live server before executing.
4. When a guide links to a file in `docs/templates/`, copy/adapt it with server-specific values instead of rewriting configs from scratch.
5. For **Docker apps**, only read `docs/awesome-docker/index.md` when the user asks to install a Docker app or you need Docker app information.

## How to Add or Update Knowledge

1. **Pick the right folder** from the **Folder Guide** (use `docs/resources/` for general/ad-hoc notes; do not invent new top-level folders).
2. **Use a lowercase kebab-case filename** (e.g., `redis-setup.md`, `0001-use-nginx.md`). Keep `docs/install/` flat.
3. **Copy the matching skeleton** from [`references/templates.md`](./references/templates.md) so required sections (Rule 4) and the back-link are consistent.
4. **Stamp & sanitize:** Add `> Updated: YYYY-MM-DD HH:MM:SS | Scope: <short note>` near the top, use placeholders instead of secrets (Rule 3), and flag unchecked facts with `[NEEDS VERIFICATION]`.
5. **Register the file:** Add or update its row in the parent folder's `index.md` (and in `docs/resources/inventory.md`, `ports-and-domains.md`, or `env-keys.md` when server specs, domains/ports, or env key names change).
6. **Add reusable files to `docs/templates/`:** Place starter configs/scripts under `docs/templates/<category>/`, list them in `docs/templates/index.md`, and link to them from the doc that uses them.
7. **Fix drift in place:** When live server output contradicts a doc, replace the stale claim directly (do not append contradictory notes) and refresh the `Updated:` stamp.
