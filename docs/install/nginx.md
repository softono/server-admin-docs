# Install: Nginx & Reverse Proxy

> Updated: 2026-12-27 12:00:00 | Scope: Initial guide from notes

Back to [install/index.md](./index.md). Reusable template: [reverse-proxy.conf](../templates/nginx/reverse-proxy.conf).

## Prerequisites

- Ubuntu server with ports `80` and `443` allowed in UFW / cloud firewall.
- Domain DNS `A`/`AAAA` record pointing to the server IP.
- TLS certificate paths ready (e.g., Certbot / existing `/etc/ssl/<domain>/`).

## Target / OS

- **OS:** Ubuntu 24.04 / 26.04 LTS (`[NEEDS VERIFICATION]` per server)
- **Config Path:** `/etc/nginx/sites-available/<domain>` symlinked to `/etc/nginx/sites-enabled/`

## Steps

1. Install and enable Nginx:
   ```bash
   sudo apt update && sudo apt install -y nginx
   sudo systemctl enable --now nginx
   ```
2. Copy [reverse-proxy.conf](../templates/nginx/reverse-proxy.conf) to `/etc/nginx/sites-available/<domain>` and replace `<DOMAIN>`, `<CERT_DIR>`, and `<PORT>`.
3. Enable the site:
   ```bash
   sudo ln -s /etc/nginx/sites-available/<domain> /etc/nginx/sites-enabled/
   ```
4. Test syntax and reload without dropping connections:
   ```bash
   sudo nginx -t && sudo systemctl reload nginx
   ```
5. Record the domain and upstream port in [ports-and-domains.md](../resources/ports-and-domains.md).

## Verification

```bash
systemctl status nginx --no-pager
sudo nginx -t
curl -I https://<DOMAIN>
```

## Rollback

```bash
sudo rm -f /etc/nginx/sites-enabled/<domain>
sudo nginx -t && sudo systemctl reload nginx
# Full uninstall (only if removing Nginx entirely):
# sudo systemctl disable --now nginx && sudo apt remove -y nginx
```
