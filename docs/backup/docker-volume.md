# Backup: Docker Named Volume

> Updated: 2026-12-27 12:00:00 | Scope: Initial guide from notes

Back to [backup/index.md](./index.md).

- **Scope:** Any Docker named volume (`<VOLUME_NAME>`, e.g., app data directory inside a container).
- **Destination:** Compressed tarball in current dir or `temp/` staging (delete from `temp/` after transfer).

## Backup Commands

Run from the directory containing `compose.yml`.

1. Stop only the target service so files are consistent:
   ```bash
   docker compose stop <SERVICE>
   ```
2. Archive the named volume read-only:
   ```bash
   docker run --rm \
     -v <VOLUME_NAME>:/data:ro \
     -v "$PWD":/backup \
     alpine \
     sh -c "cd /data && tar -czpf /backup/<VOLUME_NAME>.tar.gz ."
   ```

## Verification

```bash
ls -lh <VOLUME_NAME>.tar.gz
tar -tzf <VOLUME_NAME>.tar.gz | head -20
```

## Restore

1. On the target server (inside the `compose.yml` directory), create the named volume if missing:
   ```bash
   docker volume create <VOLUME_NAME>
   ```
2. Extract the archive into the volume:
   ```bash
   docker run --rm \
     -v <VOLUME_NAME>:/data \
     -v "$PWD":/backup \
     alpine \
     sh -c "cd /data && tar -xzpf /backup/<VOLUME_NAME>.tar.gz"
   ```
3. Verify restored size and ensure any external Docker network exists (`docker network ls | grep <NETWORK>` or `docker network create <NETWORK>`):
   ```bash
   docker run --rm -v <VOLUME_NAME>:/data:ro alpine du -sh /data
   ```
4. Start the service and inspect mounts/logs:
   ```bash
   docker compose up -d --no-deps <SERVICE>
   docker inspect <CONTAINER> --format '{{range .Mounts}}{{println .Name "->" .Destination}}{{end}}'
   docker logs --tail=50 <CONTAINER>
   ```
