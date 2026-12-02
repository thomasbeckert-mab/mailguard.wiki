# Providers

Add a mailbox under **Postfächer → Postfach hinzufügen** (Mailboxes → Add mailbox) and choose the provider;
server, port and spam folder are pre-filled. **Verbindung testen** (Test connection) works before saving and
detects the spam, trash and sent folders.

New mailboxes start in **dry run**: mailguard only logs what it would do. Check the log, then switch dry run off
under **Bearbeiten** (Edit). On its first run mailguard only sets a starting point and leaves existing mail
alone; use **Rückwirkend prüfen** (Check retroactively) to check e.g. the last 30 days once.

## Gmail – app password (simplest)

1. Enable **2-Step Verification** in your Google account.
2. Create an app password for "mailguard" at <https://myaccount.google.com/apppasswords>.
3. Enter the Gmail address and the 16-character app password (spaces don't matter).

Gmail deletes spam after 30 days on its own. mailguard moves mail with `MOVE`, which removes the INBOX label.

## Gmail – OAuth2 (optional)

Only needed if you don't want app passwords. mailguard must be reachable at a fixed address (`BASE_URL`).

1. In the [Google Cloud Console](https://console.cloud.google.com/) create a project and enable the **Gmail API**.
2. **OAuth consent screen**: type "External", set an app name, add yourself as a test user. Then set the app to
   **"In production"** – in testing mode refresh tokens expire after 7 days. Google shows an "unverified app"
   warning for the scope `https://mail.google.com/`; for private use you can confirm it.
3. **Credentials → OAuth client ID → Web application** with the authorized redirect URI
   `https://<your-BASE_URL>/oauth/google/callback`.
4. Set `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`, restart the container. The Gmail mailbox form then offers
   "Mit Google anmelden (OAuth2)" (Sign in with Google).

## Outlook.com / Hotmail / Live – OAuth2 device code

Microsoft no longer allows password sign-in for personal accounts. mailguard uses the **device code flow**, so
no public address is needed.

One-time app registration in **Microsoft Entra ID**:

1. <https://entra.microsoft.com> → **App registrations → New registration**.
2. Name `mailguard`; supported account types **Personal Microsoft accounts only** (or "Accounts in any
   organizational directory and personal Microsoft accounts"). No redirect URI.
3. **Authentication → Allow public client flows: Yes** → Save.
4. **API permissions → Add a permission → APIs my organization uses → Office 365 Exchange Online → Delegated
   permissions → `IMAP.AccessAsUser.All`** (for personal accounts it is requested at sign-in anyway).
5. Set the **Application (client) ID** as `MS_CLIENT_ID`; keep `MS_TENANT=consumers`. Restart the container.

In mailguard create the Outlook mailbox, click **Gerätecode anfordern** (Request device code), enter the code at
<https://microsoft.com/devicelogin> and sign in. The page notices the confirmation by itself.

Tokens are renewed automatically and stored encrypted. If a refresh token expires (e.g. after a password change),
the mailbox shows **"Neu anmelden"** (Sign in again) and you get a [[notification|Notifications]].

## iCloud – app-specific password

1. At <https://account.apple.com> → **Sign-In and Security → App-Specific Passwords** create a password for
   "mailguard" (requires two-factor authentication).
2. Enter the **full iCloud address** and the app-specific password.

## Generic IMAP

Enter server, port, encryption (SSL/TLS or STARTTLS), user and password. Under **Bearbeiten → Erweitert**
(Edit → Advanced) you can set the hostname patterns of your own server, used to find the trusted `Received`
header and `Authentication-Results`; if left empty, mailguard derives them from the address and server.

The server must support `MOVE` or `UIDPLUS`; otherwise mailguard does not move anything there. Deletions always
target only the affected mails (`UID EXPUNGE`).

## Options per mailbox

| Option | Meaning |
|---|---|
| Folders to check | default `INBOX`, several separated by commas |
| Retention period | at most `SPAM_RETENTION_DAYS`, can only be shortened |
| Learn Sent folder as whitelist | recipients of the last 24 months, then new ones (default on) – see [[Learning]] |
| Control folders | `mailguard/Blacklist` and `mailguard/Whitelist` (default on) – see [[Learning]] |
| IDLE | detect new INBOX mail immediately instead of only at the interval |
| Dry run | log only |
