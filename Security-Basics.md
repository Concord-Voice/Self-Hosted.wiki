Do these before you invite anyone.

1. **Use Let's Encrypt** or a certificate your users already trust. See [TLS certificates](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates).
2. **Open only the listed ports.** See [Planning your server](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server#firewall). Then check from outside your network that nothing else answers.
3. **Protect the `.env` file.** It holds the runtime database password and any storage keys. Keep it at mode `0600`. On v0.6.0, also protect the separate owner files under `/etc/concord-db/secrets`. Encrypt your backups. [Configuration and secrets](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets)
4. The [v0.6.0 installer](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/install-selfhost.sh#L195-L203) requires **Docker Engine 29.8.2 or newer**.
5. **Lock down SSH.** Verify key access before you disable password authentication and root login.
6. **Test a restore on an isolated host.** Include the bucket in your recovery plan if you use external storage. [Backups and recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery)
7. **Check security-event logging.** The [startup check](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/concord-selfhost#L226-L231) requires the protected log directory.

Found a security problem in the server? Email [security@concordvoice.com](mailto:security@concordvoice.com). Keep the report private. See [how to report a vulnerability](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/.github/SECURITY.md#reporting-a-vulnerability).

## Check the event logs

On a standard v0.6.0 installation, look under `/var/log/concord-security`. Check `control-plane/events.jsonl` and `media-plane/events.jsonl`. If you use the [Host Agent](https://github.com/Concord-Voice/Self-Hosted/wiki/Host-Actions), include `host-agent/events.jsonl`.

Check `concord-security-logrotate.timer` and available disk space. The [rotation rules](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/selfhost-security-event-logging.sh#L188-L246) use file size and a count of older files. A quiet server can keep a small log for months. Check the oldest entry against your [retention schedule](https://github.com/Concord-Voice/Self-Hosted/wiki/Data-Retention#review-logs-and-verify-disposal).

## Decide who needs what

A community moderator acts on users and channels inside the application. An instance administrator uses the separate Admin Console. The deployment user can operate the local stack and read its protected environment. Give each person the level their role requires. Keep backup access separate from ordinary moderation access. [Community permissions](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation) · [Admin Console](https://github.com/Concord-Voice/Self-Hosted/wiki/Admin-Console)

The control plane uses accounts, membership, channel structure and routing metadata to deliver messages. It stores message content as ciphertext. The object store can contain readable profile images. The host also handles signing credentials and account mail, so its integrity matters even when the client encrypts each message. [Privacy and trust](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/architecture.md#privacy-and-trust)

## Review optional services and data access

* Set the [Admin Console](https://github.com/Concord-Voice/Self-Hosted/wiki/Admin-Console) origin in `ADMIN_WEBAUTHN_RP_ORIGINS`. Review it separately from ordinary application origins in `ALLOWED_ORIGINS`.
* If you enable [phone verification](https://github.com/Concord-Voice/Self-Hosted/wiki/Phone-Verification), review the provider, delivery methods and consent text with a test account.
* Explain [screenshot access](https://github.com/Concord-Voice/Self-Hosted/wiki/Feedback-and-Screenshots) before accepting reports. Anyone with the image URL can open it while the link works.
* Set a removal schedule for local logs, external collectors and backups. The [retention policy published after v0.6.0](https://github.com/Concord-Voice/Self-Hosted/wiki/Data-Retention) limits ordinary operational data to 45 days. Recovery copies have a 30-day limit. Check actual deletion in every location.

## Help a member check a connection

Give members the exact HTTPS API address and the expected media hostname. Ask them to check both prompts in [Desktop](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In). If an address differs, cancel and confirm it with the operator before signing in. On [Mobile](https://github.com/Concord-Voice/Mobile/wiki/Sign-in-and-saved-sessions), enter the HTTPS API address without `/api/v1` in **Server**.

For [account recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery), ask which step failed and which methods remain available. Never ask for the password, recovery key, one-time code or a screenshot of backup codes.

## Respond to a credential incident

1. Identify the exposed credential and each service that uses it. A leaked SMTP credential has a different recovery path from a lost MFA encryption key.
2. For external credentials, issue a replacement scoped to the same service. Update the protected configuration and test the consumer.
3. Revoke the compromised credential at its owner. Verify the replacement and the old credential's revocation independently.
4. If someone obtained the root environment or its backup, account for every credential inside it. Preserve the MFA keys needed to read retained records and backups.
5. Keep the timeline and sanitized check results. Use the project's private security reporting channel for vulnerabilities.

Do not paste a full Compose render, environment file, recovery link or backup into an issue. For key-specific rotation effects, see [Configuration and secrets](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets#credentials-the-installer-generates).

## A copied database and a running host pose different risks

Someone who copies the database can learn account, relationship and routing metadata. Stored message ciphertext and wrapped keys alone do not reveal the conversation. An endpoint that already read a message may still hold its plaintext.

Users also trust the running server during password sign-in and recipient key lookup. An operator who changes that software changes this trust boundary. The optional [account-key authority](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-Key-Authority) has its own keys and database. Starting it alone does not turn on client verification. Avoid promising that encrypted storage protects users against every change a host administrator could make. [Privacy and trust](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/architecture.md#privacy-and-trust)
