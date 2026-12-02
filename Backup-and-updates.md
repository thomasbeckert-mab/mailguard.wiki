# Backup and updates

## Backup

Everything important is in **`/mnt/user/appdata/mailguard`** (SQLite database `mailguard.db` plus `-wal` /
`-shm`).

- Use the **Appdata Backup** plugin (Community Applications); it stops the container during the backup.
- Manually: stop the container, copy the folder, start the container.
- **`MAILGUARD_SECRET_KEY` is part of the backup.** Without the same key, stored passwords and tokens are
  unreadable after a restore. Unraid keeps it in the template on the flash drive
  (`/boot/config/plugins/dockerMan/templates-user/my-mailguard.xml`) – back up the flash drive too, or keep the
  key in your password manager.

Restore: copy the folder back and start the container with the same key.

## Updates

- **Unraid:** Docker overview → mailguard → **Update** (or "Check for updates").
- **docker compose:** `docker compose pull && docker compose up -d` (or `--build` when building from source).
- **From source:** `git pull`, rebuild, recreate the container.

Database migrations run automatically on startup. Make a backup before larger updates.
