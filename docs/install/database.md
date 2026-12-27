# Install: PostgreSQL & MySQL/MariaDB Basics

> Updated: 2026-12-27 12:00:00 | Scope: Initial guide from notes

Back to [install/index.md](./index.md). For on-demand dumps and restores, see [backup/database.md](../backup/database.md).

## Prerequisites

- `sudo` access on Ubuntu (host install) or running DB container (Docker).
- Generate strong passwords externally and store them in the password manager / app `.env` (never in `docs/`).

## Target / OS

- **OS:** Ubuntu 24.04 / 26.04 LTS or Docker container (`[NEEDS VERIFICATION]` per server)

## Steps

### PostgreSQL — Create Database & User

Host (`psql`) or Docker container (`postgres`):

```bash
# Docker example:
sudo docker exec -i postgres psql -U postgres -c "CREATE DATABASE <DB_NAME>;"
sudo docker exec -i postgres psql -U postgres -c \
  "CREATE USER <DB_USER> WITH PASSWORD '<DB_PASSWORD>'; ALTER DATABASE <DB_NAME> OWNER TO <DB_USER>; GRANT ALL PRIVILEGES ON DATABASE <DB_NAME> TO <DB_USER>;"
```

Rotate user password:

```sql
ALTER USER <DB_USER> WITH PASSWORD '<NEW_PASSWORD>';
```

### MySQL / MariaDB — Host Install

```bash
sudo apt update && sudo apt install -y mysql-server   # or mariadb-server
sudo mysql_secure_installation
sudo systemctl enable --now mysql                     # or mariadb
```

Optional UTF-8 defaults in `/etc/mysql/my.cnf`:

```ini
[client]
default-character-set = utf8mb4

[mysql]
default-character-set = utf8mb4

[mysqld]
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
```

Restart after config edits: `sudo systemctl restart mysql`.

## Verification

```bash
# PostgreSQL
sudo docker exec -i postgres psql -U postgres -c "\l"
# MySQL / MariaDB
sudo systemctl status mysql --no-pager
```

## Rollback

- Drop test DB/user (`DROP DATABASE <DB_NAME>; DROP USER <DB_USER>;`) only after confirming no app relies on it.
- Host MySQL uninstall: `sudo systemctl disable --now mysql && sudo apt remove -y mysql-server`.
