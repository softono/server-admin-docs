# Install: Docker Engine & Compose v2

> Updated: 2026-12-27 12:00:00 | Scope: Initial guide from notes

Back to [install/index.md](./index.md).

## Prerequisites

- Ubuntu server with `sudo` access and outbound HTTPS.
- Replace `creator` below if your admin username differs.

## Target / OS

- **OS:** Ubuntu 26.04 LTS (`[NEEDS VERIFICATION]` per server)
- **Packages:** `docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin`, `docker-compose-plugin`

## Steps

1. Install prerequisites:
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y ca-certificates curl
   ```
2. Add Docker's official GPG key:
   ```bash
   sudo install -m 0755 -d /etc/apt/keyrings
   sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
   sudo chmod a+r /etc/apt/keyrings/docker.asc
   ```
3. Add Docker's APT repository:
   ```bash
   sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
   Types: deb
   URIs: https://download.docker.com/linux/ubuntu
   Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
   Components: stable
   Architectures: $(dpkg --print-architecture)
   Signed-By: /etc/apt/keyrings/docker.asc
   EOF
   ```
4. Install and start Docker:
   ```bash
   sudo apt update
   sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   sudo systemctl enable --now docker
   ```
5. Allow non-root access (optional — `docker` group is root-equivalent; add only trusted users):
   ```bash
   sudo usermod -aG docker creator
   newgrp docker
   ```

## Verification

```bash
sudo docker run --rm hello-world
docker --version
docker compose version
docker buildx version
docker ps
```

## Rollback

```bash
sudo systemctl disable --now docker containerd
sudo apt purge -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo rm -f /etc/apt/sources.list.d/docker.sources /etc/apt/keyrings/docker.asc
```

*(Only remove `/var/lib/docker` if you intentionally want to delete all images and volumes.)*
