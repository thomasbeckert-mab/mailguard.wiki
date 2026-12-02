# mailguard wiki

mailguard is a self-hosted spam filter for IMAP mailboxes, packaged as a Docker container (built with Unraid in
mind). It maintains whitelists and blacklists, checks new mail in Gmail, Outlook.com, iCloud and any IMAP
mailbox, moves matches to the spam folder and removes them from there after a retention period. Several users
can share one instance; each user only sees their own mailboxes.

## How a mail is judged

mailguard evaluates every layer and records all hits, then decides: **the whitelist always wins**, otherwise
the first blacklist hit counts.

1. Personal whitelist (including learned Sent recipients, control folder and personal whitelist subscriptions)
2. Global whitelist (admin entries, global whitelist subscriptions)
3. DNSWL (online whitelists)
4. Personal blacklist
5. Global blacklist and subscribed blacklists
6. Heuristics and DNSBL

Mail is never marked as read (`BODY.PEEK`), new mailboxes start in dry run, and deletions are protected by a
safety limit.

## Pages

- [[Installation]] – Unraid template, docker compose, building from source
- [[Configuration]] – all environment variables
- [[Providers]] – Gmail (app password / OAuth2), Outlook.com (OAuth2 device code), iCloud, generic IMAP
- [[DNSBL and own resolver|DNSBL-and-own-resolver]] – online lists, Unbound, Spamhaus DQS
- [[Rules and heuristics|Rules-and-heuristics]] – rule types, heuristics, rule tester, subscriptions
- [[Learning]] – Sent whitelist, control folders, suggestions
- [[Notifications]] – Apprise
- [[Backup and updates|Backup-and-updates]]
- [[Troubleshooting]]
- [[FAQ]]

> The web interface is currently in German. Menu names on these pages are given in German with an English
> translation in parentheses.
