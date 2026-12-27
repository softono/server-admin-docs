# Install: Node.js & npm (NVM)

> Updated: 2026-12-27 12:00:00 | Scope: Initial guide from notes

Back to [install/index.md](./index.md). On aaPanel servers, see the `www` npm cache fix in [aapanel.md](../resources/software/aapanel.md).

## Prerequisites

- Linux/macOS/WSL: `curl` installed.
- Native Windows: uninstall standalone Node.js first to avoid `PATH` conflicts.

## Target / OS

- **OS:** Ubuntu / macOS / WSL (NVM) or Windows (`nvm-windows`)
- **Version:** Latest LTS (`[NEEDS VERIFICATION]` per server/project)

## Steps

### Linux / macOS / WSL

1. Install NVM (check latest release tag if needed):
   ```bash
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.8/install.sh | bash
   ```
   *(On fresh macOS Zsh, run `touch ~/.zshrc` beforehand.)*
2. Reload shell profile:
   ```bash
   source ~/.bashrc   # or: source ~/.zshrc
   ```
3. Install LTS Node.js (includes npm):
   ```bash
   nvm install --lts
   ```

### Windows (Native)

1. Download and run `nvm-setup.exe` from `https://github.com/coreybutler/nvm-windows/releases`.
2. In an Administrator PowerShell/CMD window:
   ```powershell
   nvm install lts
   nvm use lts
   ```

### Common NVM Commands

- `nvm ls` — list installed versions
- `nvm install 24` / `nvm use 24` — install or switch major version
- `nvm alias default 24` — set default version (Linux/macOS)

## Verification

```bash
node -v
npm -v
```

## Rollback

- **Linux/macOS:** `rm -rf ~/.nvm` and remove the `NVM_DIR` lines from `~/.bashrc` or `~/.zshrc`.
- **Windows:** uninstall `NVM for Windows` via Settings → Apps → Installed apps.
