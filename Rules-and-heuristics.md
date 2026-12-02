# Rules and heuristics

## Order of evaluation

mailguard evaluates all layers and records every hit; the decision is "whitelist always wins, otherwise the
first blacklist hit":

1. Personal whitelist (incl. Sent recipients, control folder, personal whitelist subscriptions)
2. Global whitelist (admin, global whitelist subscriptions)
3. DNSWL
4. Personal blacklist
5. Global blacklist and subscribed blacklists
6. Heuristics and DNSBL

Every rule already carries a weight; a scoring system is planned for a later phase.

## Rule types

Add entries under **Listen & Regeln** (Lists & rules) via quick entry: rule type, value, scope (all mailboxes or
one) and a comment.

| Rule type | Example | Matches |
|---|---|---|
| Exact address | `news@example.com` | the sender address |
| Domain | `example.com` | the domain and all subdomains |
| Wildcard | `*@*.xyz`, `*.xyz` | `*` = any characters, `?` = one character; with `@` the whole address, without `@` the domain |
| Regex | `^promo[0-9]+@` | sender address, case-insensitive (invalid or overly long patterns are rejected) |
| Subject | `Gewinnspiel` | subject contains text, or matches a regex |
| Header | `X-Mailer` contains `MassMail` | any header: contains / regex / wildcard |

Admins maintain global entries. Global entries and subscribed lists can be switched off for yourself with
**"Für mich aus"** (Off for me). Lists can be imported and exported as TXT, CSV or JSON.

## Heuristics

Heuristics only trust headers added by your own provider; `Authentication-Results` injected by the sender are
ignored. Each heuristic can be switched off per user.

| Heuristic | Default | Triggers when |
|---|---|---|
| DMARC / SPF | on | your provider reports `dmarc=fail` or `spf=fail` (`spf=softfail` optional) |
| Spoofed display name | on | the display name contains a protected brand (PayPal, Amazon, Sparkasse, DHL, …) but the sender domain doesn't belong to it – also with tricks like "PayPaI" or "Amaz0n" |
| Lookalike domain | on | the sender domain resembles a protected domain (typos, 0/o, 1/l, homoglyphs, punycode) without being identical, e.g. `paypa1.de` |
| DKIM missing or invalid | off | no valid DKIM signature (many small senders don't sign, hence off by default) |

The protected brands and their domains come pre-filled and can be maintained by the admin.

DNSBL/URIBL hits are also part of layer 6 – see [[DNSBL and own resolver|DNSBL-and-own-resolver]].

## Rule tester

**Regeltester** (Rule tester): paste mail headers or pick a mail from a mailbox. mailguard shows step by step
which rules would match and why – including sender IP, authentication results and DNSBL responses. Nothing
happens in the mailbox.

## Subscribing to external lists

Under **Abos & DNSBL → Abo hinzufügen** (Add subscription) pick a preset (e.g. disposable email domains) or enter
your own HTTPS URL.

- Downloaded at the configured interval (default daily), honouring ETag / Last-Modified.
- Entries are replaced completely on each update.
- If a new version is **empty or more than 50 % smaller**, it is discarded and the previous one stays active.
- Formats: one entry per line (`#` comments, hosts format), CSV, JSON or mailguard's own export. Max. 50 MB.

The admin creates global subscriptions; users can create their own if `ALLOW_USER_SUBSCRIPTIONS=true`.

## What happens to spam

- Matches are moved to the mailbox's spam folder (never marked as read).
- The daily cleanup (03:00) removes spam older than the retention period – by default only mail mailguard moved
  itself (`SPAM_DELETE_SCOPE=mailguard`), first to the trash (`TRASH_BEFORE_DELETE=true`).
- If more than `DELETE_SAFETY_LIMIT` mails would be affected, the cleanup aborts and notifies you.
