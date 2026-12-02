# Installation

The image is built automatically from the repository and published as `ghcr.io/thomasbeckert-mab/mailguard`
(tag `latest` for the current state of `master`, `1.2.3` / `1.2` for tagged releases).

## Unraid (template)

1. Download the template in the Unraid terminal:
   ```bash
   wget -O /boot/config/plugins/dockerMan/templates-user/my-mailguard.xml https://raw.githubusercontent.com/thomasbeckert-mab/mailguard/master/unraid/mailguard.xml
   ```
2. **Docker → Add Container → Template: mailguard**.
3. Required fields:
   - **MAILGUARD_SECRET_KEY** – generate once and **never change it**, otherwise stored credentials become
     unreadable:
     ```bash
     openssl rand -base64 48 | tr -d '/+=\n' | cut -c1-48
     ```
   - **ADMIN_PASSWORD** – password of the first admin (at least 10 characters).
4. If port 8080 is taken on the host, enter another host port for **WebUI-Port** (e.g. 8095).
5. **Apply.** Data lives in `/mnt/user/appdata/mailguard`; database migrations run automatically on startup.

## docker compose

```bash
git clone https://github.com/thomasbeckert-mab/mailguard.git && cd mailguard
cp .env.example .env    # set MAILGUARD_SECRET_KEY and ADMIN_PASSWORD
docker compose up -d --build
```

The compose file maps port 8080 and mounts `/mnt/user/appdata/mailguard` as `/config` – adjust the path for
non-Unraid hosts. An optional Unbound resolver is included as the `unbound` profile, see
[[DNSBL and own resolver|DNSBL-and-own-resolver]].

## Building from source on the server

```bash
git clone https://github.com/thomasbeckert-mab/mailguard.git /mnt/user/appdata/mailguard-src
cd /mnt/user/appdata/mailguard-src && docker build -t mailguard:latest .
```

Then set `Repository` to `mailguard:latest` in the Unraid template.

## First start

1. Open the web interface (Unraid: container icon → **WebUI**) and sign in with `ADMIN_USER` / `ADMIN_PASSWORD`.
2. Change the password under **Profil** (Profile). `ADMIN_PASSWORD` only takes effect on the very first start,
   when no users exist yet.
3. Create further users under **Administration → Benutzer** (Users). There you can also lock users, reset
   passwords and change roles.

Each user only sees their own mailboxes, lists, suggestions and logs. The admin sees statistics per user but no
senders, subjects or credentials of other users' mailboxes. After five wrong password attempts an account is
locked for 15 minutes.

Next: add a mailbox – see [[Providers]].

## Container details

- Runs as `PUID:PGID` (default `99:100`, Unraid's `nobody:users`), not as root.
- Health check: `GET /health` on port 8080.
- On stop mailguard finishes running work cleanly (SIGTERM, up to 30 seconds; the template sets
  `--stop-timeout 30`).
