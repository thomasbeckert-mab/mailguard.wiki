# Troubleshooting

## Container doesn't start / "MAILGUARD_SECRET_KEY muss gesetzt sein"

`MAILGUARD_SECRET_KEY` must be set, otherwise the app refuses to start. If you changed it after mailboxes were added, stored credentials and tokens
can't be decrypted anymore – restore the original key, or re-enter the credentials of every mailbox.

## Port 8080 already in use

Change the host port of **WebUI-Port** in the Unraid template (e.g. 8095). The container port stays 8080.

## Can't sign in after changing `ADMIN_PASSWORD`

`ADMIN_PASSWORD` only applies on the very first start. Change passwords in the web interface under **Profil**;
an admin can reset other users' passwords under **Administration → Benutzer**. After five failed attempts an
account is locked for 15 minutes.

## Login works on HTTP but the session is lost

With `BASE_URL=https://…` cookies are marked Secure and are only sent over HTTPS. If you access mailguard via
plain HTTP in the LAN, leave `BASE_URL` empty or use the HTTPS address.

## Mailbox shows "Neu anmelden" (Sign in again)

The OAuth refresh token expired (password change, revoked access, Google app still in testing mode – tokens
expire after 7 days there). Sign in again from the mailbox page. See [[Providers]].

## Gmail / iCloud authentication fails

Use an **app password** (Gmail) or **app-specific password** (iCloud), not your normal password. Both require
two-factor authentication. For iCloud enter the full address.

## Nothing is moved

- Is the mailbox (or the whole instance via `DRY_RUN`) still in **dry run**? New mailboxes start in dry run.
- On the first run mailguard only sets a starting point; existing mail is left untouched. Use
  **Rückwirkend prüfen** (Check retroactively).
- Is the sender whitelisted (e.g. learned from your Sent folder)? The whitelist always wins.
- Use the **Regeltester** (Rule tester) with the mail's headers to see every step.
- The server must support `MOVE` or `UIDPLUS`.

## DNSBL always returns errors or nothing

- Spamhaus, URIBL and DNSWL.org need your own **recursive** resolver – see
  [[DNSBL and own resolver|DNSBL-and-own-resolver]].
- `127.255.255.254` (Spamhaus) means the query went through a public resolver: check that `DNSBL_RESOLVER` is
  set and that Unbound's `forward-records.conf` is mounted and empty.
- Right after Unbound starts its cache is empty; give it a few minutes.
- After five errors in a row a list is paused; re-enable it under **Abos & DNSBL** once the resolver works.
- If the sender IP can't be determined reliably (unknown `Received` layout), the IP check is skipped. For
  generic IMAP servers set the hostname patterns under **Bearbeiten → Erweitert**.

## Cleanup aborted

The cleanup stops when more than `DELETE_SAFETY_LIMIT` mails would be removed. Check the log, then raise the
limit temporarily if this is expected (e.g. after switching `SPAM_DELETE_SCOPE` to `all`).

## Logs

- Container logs: Unraid Docker → mailguard → **Logs**, or `docker logs mailguard`.
- More detail: `LOG_LEVEL=DEBUG` (passwords and tokens are never logged).
- Per-mail decisions are in the **Protokoll** (Log) page of the web interface.
