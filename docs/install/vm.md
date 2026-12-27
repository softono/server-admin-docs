# Install: Base VM Setup & Hardening

> Updated: 2026-12-27 12:00:00 | Scope: Initial guide from notes

Back to [install/index.md](./index.md). For Oracle Cloud `iptables`/NSG quirks, see [oracle-cloud.md](../resources/software/oracle-cloud.md).

## Prerequisites

- Fresh Ubuntu VM with SSH access as the initial sudo user (e.g., `ubuntu`).
- Existing SSH public key already authorized on the VM.

## Target / OS

- **OS:** Ubuntu 24.04 / 26.04 LTS (`[NEEDS VERIFICATION]` per server)
- **Admin User:** `creator` (adjust as needed)

## Steps

### 1. Create Admin User with SSH Key

```bash
sudo adduser --disabled-password --gecos "" creator
sudo usermod -aG sudo creator
sudo mkdir -p /home/creator/.ssh
sudo cp /home/ubuntu/.ssh/authorized_keys /home/creator/.ssh/
sudo chown -R creator:creator /home/creator/.ssh
sudo chmod 700 /home/creator/.ssh && sudo chmod 600 /home/creator/.ssh/authorized_keys
```

Optional hostname change: `sudo hostnamectl set-hostname <hostname>`.

Keep the original `ubuntu` session open until `ssh creator@<SERVER_IP>` and `sudo whoami` both work in a new terminal.

### 2. Add 4 GB Swap File

Skip if `sudo swapon --show` already reports sufficient swap:

```bash
sudo fallocate -l 4G /swapfile
# Fallback if fallocate fails (e.g. Btrfs/ZFS):
# sudo dd if=/dev/zero of=/swapfile bs=1M count=4096 status=progress
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Optional tuning (prefer RAM on servers):

```bash
printf "vm.swappiness=10\nvm.vfs_cache_pressure=50\n" | sudo tee /etc/sysctl.d/99-swap.conf
sudo sysctl --system
```

### 3. Configure UFW Firewall

Allow SSH **before** enabling UFW to avoid lockout:

```bash
sudo apt update && sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh       # or custom port: sudo ufw allow <PORT>/tcp
sudo ufw allow http      # 80
sudo ufw allow https     # 443
sudo ufw enable
```

### 4. Install & Enable Fail2Ban

```bash
sudo apt install -y fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

Set in `/etc/fail2ban/jail.local`:

```ini
[DEFAULT]
bantime = 1h
findtime = 10m
maxretry = 5
ignoreip = 127.0.0.1/8 ::1
banaction = ufw
banaction_allports = ufw

[sshd]
enabled = true
port = ssh
backend = systemd
bantime = 24h
```

```bash
sudo systemctl enable --now fail2ban
```

## Verification

```bash
id creator && sudo whoami
sudo swapon --show && free -h
sudo ufw status verbose
sudo fail2ban-client status sshd
```

## Rollback

- **User:** `sudo deluser --remove-home creator` (only from another sudo session).
- **Swap:** `sudo swapoff /swapfile && sudo rm -f /swapfile` and remove the `/swapfile` line from `/etc/fstab`.
- **UFW / Fail2Ban:** `sudo ufw disable` · `sudo systemctl disable --now fail2ban`.
