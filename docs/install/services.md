# Install: Web Permissions, Samba & Services

> Updated: 2026-12-27 12:00:00 | Scope: Initial guide from notes

Back to [install/index.md](./index.md).

## Prerequisites

- `sudo` access on Ubuntu.
- Admin user (e.g., `creator`) and web user (`www` / `www-data`).

## Target / OS

- **OS:** Ubuntu 24.04 / 26.04 LTS (`[NEEDS VERIFICATION]` per server)
- **Web Roots:** `/www/wwwroot/{dev,demo,live}` and `/www/wwwroot/app`

## Steps

### 1. Shared `web` Group & Web Root Permissions

```bash
sudo groupadd -f web
sudo usermod -aG web www
sudo usermod -aG web creator
```

Apply group-writable + setgid permissions per web root (`dev`, `demo`, `live`). Prune immutable `.user.ini` (aaPanel) so the command doesn't abort:

```bash
p=/www/wwwroot/dev
sudo find "$p" -name .user.ini -prune -o -exec chgrp web {} +
sudo find "$p" -name .user.ini -prune -o -exec chmod g+rwX {} +
sudo find "$p" -type d -exec chmod g+s {} +
```

App folder ownership (Docker apps):

```bash
sudo chown -R creator:docker /www/wwwroot/app
```

*(Alternative ACL approach: `sudo apt install -y acl && sudo setfacl -R -m u:creator:rwX /www/wwwroot`.)*

### 2. Optional: Samba Share for Web/Storage Folders

```bash
sudo apt update && sudo apt install -y samba
sudo systemctl enable --now smbd
sudo useradd -m -s /usr/sbin/nologin samba
sudo usermod -aG web samba
sudo smbpasswd -a samba   # set Samba password (do not save in docs/)
```

Back up `/etc/samba/smb.conf`, add shares with `force group = web`, `create mask = 0664`, `directory mask = 2775`, then validate and reload:

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
testparm -s && sudo systemctl reload smbd
```

Restrict SMB in UFW to your trusted IP only:

```bash
sudo ufw delete allow Samba
sudo ufw allow from <TRUSTED_IP> to any app Samba
```

### 3. Systemd Service Basics

```bash
sudo systemctl enable --now <service>
sudo systemctl status <service> --no-pager
sudo journalctl -u <service> -n 50 --no-pager
```

## Verification

```bash
groups creator www
ls -ld /www/wwwroot/dev /www/wwwroot/app
sudo pdbedit -L          # if Samba installed
testparm -s              # if Samba installed
```

## Rollback

- **Samba:** restore `/etc/samba/smb.conf.bak`, `sudo systemctl disable --now smbd`, remove UFW rule.
- **Permissions:** restore original ownership (`chown`) or ACLs (`setfacl -b`) per affected path.
