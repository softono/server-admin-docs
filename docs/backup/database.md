# Backup: Databases (PostgreSQL & MySQL/MariaDB)

> Updated: 2026-12-27 12:00:00 | Scope: Initial guide from notes

Back to [backup/index.md](./index.md).

- **Scope:** Single database dump/export (`.sql`).
- **Destination:** Local path or `temp/` staging during transfer (never commit `.sql` dumps or store credentials in `docs/`).

## Backup Commands

### PostgreSQL (Docker)

```bash
sudo docker exec -t postgres pg_dump -U postgres -d <DB_NAME> -F p -f - > <DB_NAME>.sql
```

### MySQL / MariaDB (Host or Docker)

```bash
# Host:
mysqldump -u <DB_USER> -p <DB_NAME> > <DB_NAME>.sql

# Docker (MariaDB):
sudo docker exec mariadb mariadb-dump -h 127.0.0.1 -u root -p'<DB_ROOT_PASSWORD>' <DB_NAME> > <DB_NAME>.sql
```

## Verification

```bash
ls -lh <DB_NAME>.sql
head -n 20 <DB_NAME>.sql
tail -n 20 <DB_NAME>.sql
```

Confirm non-zero size and no error output inside the dump.

## Restore

1. Ensure the target database exists and stop app writers if needed.
2. Restore:
   ```bash
   # PostgreSQL (Docker):
   sudo docker exec -i postgres psql -U postgres -d <DB_NAME> < <DB_NAME>.sql

   # PostgreSQL (host/custom binary, e.g. aaPanel):
   psql -h 127.0.0.1 -p 5432 -U postgres -d <DB_NAME> -f <DB_NAME>.sql

   # MariaDB (Docker):
   sudo docker exec -i mariadb mariadb -u root -p'<DB_ROOT_PASSWORD>' <DB_NAME> < <DB_NAME>.sql
   ```
3. Restart app services and verify table counts / app health.
