# Learning

mailguard learns from your own mail activity in three ways.

## Sent folder → whitelist

Enabled per mailbox (default on). On the first run mailguard reads the Sent folder of the last 24 months, later
only new mail. All recipients (To, Cc) are added to your personal whitelist with source "Gesendet" (Sent).

- Your own addresses are not added.
- Addresses that are on a blacklist are not added either; they show up as a conflict suggestion instead.

## Control folders

mailguard creates two folders in every mailbox (name configurable, can be disabled per mailbox):

| Folder | Effect |
|---|---|
| `mailguard/Blacklist` | the sender is added to your blacklist, the mail moves to the spam folder |
| `mailguard/Whitelist` | the sender is added to your whitelist, the mail moves to the INBOX |

This lets you maintain your lists from any mail client, including your phone: just drag the mail into the
folder.

- Per mailbox you choose whether the **address** (default) or the **whole domain** is learned.
- If three addresses of the same domain end up in the blacklist folder, mailguard suggests blocking the domain.
- Every action is logged with source "Steuerordner" (control folder).
- In dry run the control folders are inactive.

## Suggestions from what you do

Shown under **Vorschläge** (Suggestions) – never applied automatically:

- **Rescued mail:** if you move a mail that mailguard moved back to the INBOX, the sender is suggested as a
  whitelist candidate, together with the rule that matched and the option to switch that rule off for you. The
  mail is not moved again.
- **Mail you mark as spam:** if you move mail into the spam folder yourself, the sender is suggested as a
  blacklist candidate. Mail your provider's own spam filter put there directly is not counted.
