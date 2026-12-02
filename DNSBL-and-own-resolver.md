# DNSBL and own resolver

## Online lists

mailguard supports DNSBL (IP), RHSBL (sender domain), URIBL (links in the mail) and DNSWL (online whitelist)
according to RFC 5782. Add them under **Abos & DNSBL → DNSBL hinzufügen** (Subscriptions & DNSBL → Add DNSBL)
from a preset. No list is active by default. Before enabling one, click **Testeintrag prüfen** (Check test
entry) and read the linked terms of use.

| Preset | Type | Note |
|---|---|---|
| Spamhaus ZEN | IP | free under a fair-use policy, needs your own resolver |
| Spamhaus DBL | Domain + links | needs your own resolver |
| Spamhaus ZRD | Domain + links | newly registered domains; only with a free DQS key |
| SpamCop | IP | |
| Mailspike | IP | |
| Barracuda BRBL | IP | free registration of the resolver's IP required |
| SURBL | Links | free for small installations |
| URIBL | Links | needs your own resolver |
| DNSWL.org | Whitelist | a hit acts as whitelist, needs your own resolver |

SORBS is not included – it was shut down in June 2024.

How results are handled:

- Error/status codes of the lists (e.g. `127.255.255.254` at Spamhaus, "public resolver") never count as hits.
- After five errors in a row mailguard pauses the list (admins are notified for global lists).
- The sender IP is taken from the first `Received` header added by **your own provider**. If it can't be
  determined reliably, the IP check is skipped for that mail instead of guessing.
- If a lookup fails (e.g. cold resolver cache), mailguard continues without a DNSBL result.

## Why you need your own resolver

Spamhaus, URIBL and DNSWL.org refuse queries coming through public resolvers (8.8.8.8, 1.1.1.1, Quad9, often
also your ISP's router) or answer only with error codes. A **recursive** resolver that talks to the root
servers itself solves this – the lists then see your own IP.

### Unbound on Unraid

The image `mvance/unbound` forwards all queries to Cloudflare by default. That forwarding must be **off**, which
is what the intentionally empty
[`docker/unbound/forward-records.conf`](https://github.com/thomasbeckert-mab/mailguard/blob/master/docker/unbound/forward-records.conf)
does.

```bash
mkdir -p /mnt/user/appdata/unbound
wget -O /mnt/user/appdata/unbound/forward-records.conf https://raw.githubusercontent.com/thomasbeckert-mab/mailguard/master/docker/unbound/forward-records.conf
```

```bash
docker run -d --name unbound --restart unless-stopped -p 5335:53/udp -p 5335:53/tcp -v /mnt/user/appdata/unbound/forward-records.conf:/opt/unbound/etc/unbound/forward-records.conf:ro mvance/unbound:1.22.0
```

Set `DNSBL_RESOLVER=<IP of the Unraid server>:5335` (e.g. `192.168.1.10:5335`) and restart mailguard.
**Abos & DNSBL** then shows "Eigener Resolver: …" (Own resolver), and **Testeintrag prüfen** for Spamhaus ZEN
should return `127.0.0.2`.

You can verify the resolver from any machine on the LAN:

```bash
dig @192.168.1.10 -p 5335 2.0.0.127.zen.spamhaus.org +short
```

Expected answer: `127.0.0.2` (and more test codes). `127.255.255.254` means the query still goes through a
public resolver – check that `forward-records.conf` is mounted and empty.

### Unbound with docker compose

```bash
docker compose --profile unbound up -d
```

and in `.env`: `DNSBL_RESOLVER=172.20.0.53`.

Right after startup Unbound's cache is empty and the first queries may fail; after a few minutes the lists
answer in 10–50 ms.

## Spamhaus DQS

Spamhaus offers a free **Data Query Service** key for non-commercial use with low volume. Set it as
`SPAMHAUS_DQS_KEY`:

- Spamhaus ZEN and DBL are then queried via the DQS zones (`<key>.zen.dq.spamhaus.net`, …).
- Spamhaus ZRD (zero-reputation domains, registered within the last 24 hours) is only available with the key.

The key is stored encrypted like all other secrets.
