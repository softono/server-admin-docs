# server-admin-docs

A ready-to-use, modular server-administration knowledge folder for managing servers, installing software, hosting websites, deploying Docker apps from [softono/awesome-docker-apps](https://github.com/softono/awesome-docker-apps), running on-demand backups, and transferring projects (inspired by [softono/docs](https://github.com/softono/docs)).

Repository: https://github.com/softono/server-admin-docs

## Installation

1. **Clone this repository:**
   ```bash
   git clone https://github.com/softono/server-admin-docs.git
   cd server-admin-docs
   ```

2. **Clone `awesome-docker-apps` into the root `awesome-docker-apps/` folder (gitignored):**
   ```bash
   git clone --depth 1 https://github.com/softono/awesome-docker-apps.git awesome-docker-apps
   ```
   To pull upstream updates later:
   ```bash
   git -C awesome-docker-apps pull
   ```

3. **Open the folder with your AI agent.** [`AGENTS.md`](./AGENTS.md) applies the rules automatically, and `docs/` ships ready to use.

## Searching & Using Docker Apps Directly

All templates live locally in `awesome-docker-apps/` (each app in `awesome-docker-apps/<app>/` with `README.md`, `compose.yml`, `.env.example`, and optional `## Included Files`).

**Search the catalog:**

- **PowerShell:** `Select-String -Path awesome-docker-apps\README.md -Pattern "n8n|automation"`
- **Bash:** `grep -iE "n8n|automation" awesome-docker-apps/README.md`

**Search tags/env/images inside app folders:**

- **PowerShell:** `Select-String -Path awesome-docker-apps\*\README.md -Pattern "postgres"`
- **Bash:** `grep -ril "postgres" awesome-docker-apps/*/README.md`

Follow [docs/awesome-docker/workflow.md](./docs/awesome-docker/workflow.md) to copy, configure `.env` (`scripts/setup.sh` or `setup.ps1`), deploy, and record the app in `docs/`.

## Repository Layout

```text
.
├── .gitignore
├── AGENTS.md
├── LICENSE
├── README.md
├── awesome-docker-apps/     # Local clone (gitignored)
├── docs/                    # Server knowledge base & reusable config templates
├── references/
│   └── templates.md         # Doc skeletons for adding new knowledge
└── temp/                    # Transfer download staging (gitignored except .gitkeep)
```

## License

[MIT](./LICENSE) © 2026 Himanshu
