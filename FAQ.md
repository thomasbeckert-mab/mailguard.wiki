# FAQ

**Does mailguard mark my mail as read?**
No. It only reads headers with `BODY.PEEK`, which never sets the `\Seen` flag.

**Does it delete mail?**
Only mail in the spam folder that is older than the retention period – by default only mail mailguard moved
itself, and first into the trash. A safety limit aborts the cleanup if too many mails would be affected.

**What happens to my existing mail when I add a mailbox?**
Nothing. The first run only sets a starting point. Use **Rückwirkend prüfen** (Check retroactively) to check
older mail once.

**Can several people use one instance?**
Yes. Each user only sees their own mailboxes, lists, suggestions and logs. The admin sees statistics per user,
but no senders, subjects or credentials of other users.

**Which providers are supported?**
Gmail (app password or OAuth2), Outlook.com/Hotmail/Live (OAuth2 device code), iCloud (app-specific password)
and any IMAP server with SSL/TLS or STARTTLS. See [[Providers]].

**Do I need a public address?**
No – except for Gmail OAuth2 and OIDC sign-in, which need `BASE_URL`. Outlook uses the device code flow and works
without one.

**Why do I need my own DNS resolver?**
Several DNSBLs block queries from public resolvers. See [[DNSBL and own resolver|DNSBL-and-own-resolver]].

**Where are my credentials stored?**
In the SQLite database, encrypted with Fernet using `MAILGUARD_SECRET_KEY`. User passwords are hashed with
Argon2id.

**Is there an English user interface?**
The interface is currently German; the texts are prepared for translation (gettext `_()`).

**Can I sign in with Authentik / Authelia?**
Yes, via OIDC (`OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`) or a trusted proxy header
(`AUTH_PROXY_HEADER`). See [[Configuration]].

**Does mailguard work without Unraid?**
Yes – it's a normal Docker image; use docker compose or `docker run`. See [[Installation]].
