# Templates

> Updated: 2026-12-27 12:00:00 | Scope: Initial bootstrap

Back to [AGENTS.md](../../AGENTS.md).

Secret-free reusable configs and scripts. Use placeholders like `<DOMAIN>`, `<CERT_DIR>`, and `<PORT>`. For Markdown doc skeletons, see [references/templates.md](../../references/templates.md).

| Template | Type | Referenced By | Notes |
| :--- | :--- | :--- | :--- |
| [nginx/reverse-proxy.conf](./nginx/reverse-proxy.conf) | Nginx | [install/nginx.md](../install/nginx.md) | HTTPS redirect + SSL/HTTP2 + WebSocket reverse proxy |
