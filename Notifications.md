# Notifications

mailguard sends notifications via [Apprise](https://github.com/caronc/apprise/wiki), so almost every service
works.

Under **Profil → Benachrichtigungen** (Profile → Notifications) enter an Apprise URL and check it with
**Testnachricht senden** (Send test message). Examples:

| Service | URL |
|---|---|
| ntfy | `ntfys://ntfy.sh/my-topic` |
| Gotify | `gotifys://host/token` |
| Telegram | `tgram://bot-token/chat-id` |
| Email | `mailtos://user:pass@mail.example.org` |

Apprise URLs are stored encrypted.

## What you are notified about

- sign-in errors of a mailbox
- expired OAuth tokens (mailbox shows "Neu anmelden" / Sign in again)
- the cleanup run hitting `DELETE_SAFETY_LIMIT`

Admins additionally get:

- errors of global subscriptions
- global DNSBLs paused after repeated errors
