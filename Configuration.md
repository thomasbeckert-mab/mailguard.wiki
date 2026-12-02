# Configuration

mailguard is configured with environment variables (Unraid template fields, or `.env` for docker compose).
Everything else – mailboxes, lists, heuristics, notifications – is configured in the web interface.

| Variable | Default | Meaning |
|---|---|---|
| `MAILGUARD_SECRET_KEY` | – | **Required.** Key used to encrypt credentials and tokens (Fernet). Never change it. |
| `ADMIN_USER` | – | First admin, created on the first start if no users exist |
| `ADMIN_PASSWORD` | – | Password of the first admin (min. 10 characters); later changes have no effect |
| `SPAM_RETENTION_DAYS` | `30` | Days until mail is removed from the spam folder. Per mailbox it can only be shortened. |
| `SPAM_DELETE_SCOPE` | `mailguard` | `mailguard` = only remove mail mailguard moved itself; `all` = everything in the spam folder (by date received) |
| `TRASH_BEFORE_DELETE` | `true` | Move expired mail to the trash first instead of deleting it immediately |
| `DELETE_SAFETY_LIMIT` | `500` | The cleanup run aborts (and notifies) if more mails would be affected |
| `POLL_INTERVAL_MINUTES` | `5` | Check interval in minutes |
| `DRY_RUN` | `false` | Simulate globally – nothing is moved or deleted, only logged |
| `LOG_RETENTION_DAYS` | `90` | Log retention in days |
| `ALLOW_REGISTRATION` | `false` | Allow self-registration of new users |
| `ALLOW_USER_SUBSCRIPTIONS` | `true` | Users may create their own list subscriptions and DNSBLs |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | – | Optional: Gmail via OAuth2, see [[Providers]] |
| `MS_CLIENT_ID` | – | Required for Outlook.com/Hotmail: application ID from Microsoft Entra ID |
| `MS_TENANT` | `consumers` | Microsoft tenant; `consumers` for personal accounts |
| `BASE_URL` | – | Public URL, e.g. `https://mailguard.example.org`. Needed for Google OAuth and OIDC. With `https://` cookies are marked Secure. |
| `OIDC_ISSUER` / `OIDC_CLIENT_ID` / `OIDC_CLIENT_SECRET` | – | Optional sign-in via OIDC (Authentik, Authelia, …) |
| `AUTH_PROXY_HEADER` | – | Optional sign-in via a header set by a reverse proxy (e.g. `Remote-User`) |
| `DNSBL_RESOLVER` | – | Own DNS resolver for DNSBL queries, e.g. `192.168.1.10:5335` |
| `SPAMHAUS_DQS_KEY` | – | Optional free Spamhaus DQS key |
| `PUID` / `PGID` | `99` / `100` | User and group ID the process runs as |
| `TZ` | `Europe/Berlin` | Time zone for display and scheduled jobs |
| `LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING`, `ERROR`. Passwords and tokens are never logged. |

Boolean values accept `true/false`, `1/0`, `yes/no`, `on/off`. Invalid numbers fall back to the default.

## Scheduled jobs

All times are in the `TZ` time zone.

| Job | When |
|---|---|
| Check mailboxes | every `POLL_INTERVAL_MINUTES` (plus IDLE for the INBOX if enabled per mailbox) |
| Spam cleanup | daily at 03:00 |
| Refresh subscriptions | every 30 minutes, each list according to its own interval |
| Log cleanup / maintenance | daily at 04:30 |

## Security notes

- For access from the internet, put mailguard behind a reverse proxy with HTTPS and set `BASE_URL` to the
  `https://` address.
- Only set `AUTH_PROXY_HEADER` if mailguard is reachable **exclusively** through the proxy – otherwise anyone
  could send the header themselves.
- Keep `MAILGUARD_SECRET_KEY` with your backups – see [[Backup and updates|Backup-and-updates]].
