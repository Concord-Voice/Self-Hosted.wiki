Keep any working device signed in until you know how you will recover your account. First check the [Desktop connection and sign-in method](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In). Each self-hosted instance has separate accounts.

For the steps on your device, see [Desktop account recovery](https://github.com/Concord-Voice/Desktop/wiki/Recovering-your-account) or [Mobile account recovery](https://github.com/Concord-Voice/Mobile/wiki/Account-access-and-recovery). The controls below describe Desktop v0.6.3.

**If you need your old messages, stop at any warning about permanent data loss.**

A password reset with the original account key can preserve encrypted history. An account reset replaces that key.

| What you still have | What to try |
| --- | --- |
| Your password, but no access to your usual second factor | Select **Choose another form of verification** if available. Use another enrolled method or **Backup Code** if offered. |
| A saved account recovery key | Verify the account, then use **Recover Account** below. An MFA backup code cannot replace this key. |
| A signed-in device that you previously designated as trusted | Use **Recover from trusted device instead** if the app offers it. Both devices must confirm the exchange. |
| A server backup after a host failure | The operator can [restore service](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery). You still need the credentials and keys for your account. |

## Reset a forgotten password

Keep the same server connection throughout recovery.

1. On **Welcome Back**, select **Forgot password?**
2. Enter the account email and select **Send Recovery Code**.
3. Enter the six-digit email code and select **Verify Code**.
4. Complete each additional check the server requests. A phone code can be one of several checks.
5. If you have your recovery key, enter it in **Recovery Key** and select **Recover Account**. Otherwise, check for the trusted-device option below.
6. When **New Password** appears, enter and confirm your new password. Select **Reset Password**.
7. Wait for **Password Reset Complete**. Sign in with your new password and open a message from before the reset.

A successful password reset revokes the previous sessions. If Desktop reports that the recovery context changed, return to the correct account and request a new code.

**If the last step returns HTTP 503**, check whether your new password works before you start over. The server can [report an error after a reset](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/api/openapi.yaml#L1312-L1313). If you still need recovery, start a new request. Do not resubmit the old code.

### If a phone check is still required

In **Hardened Mode**, you must verify both email and phone during recovery. The server can also require an authenticator app or security key. If delivery stops, disabling phone verification on the server leaves those requirements in place.

If you still know your password, try another enrolled sign-in method. If Mobile cannot complete a required phone check, use [Desktop](https://github.com/Concord-Voice/Desktop/wiki/Signing-in-and-setting-up-MFA) on the same instance. Once signed in, check your phone settings. [Phone verification for operators](https://github.com/Concord-Voice/Self-Hosted/wiki/Phone-Verification) explains how to check delivery and restore service.

## Compare the two devices

You need two compatible clients and an existing trusted device for the same account. In Desktop v0.6.3, **Designate This Device** does not enroll a device. A device that can sign in is not necessarily a trusted recovery device.

1. On the recovering device, select **Recover from trusted device instead**. This option can also appear on the data-loss warning screen.
2. On the trusted device, open **Settings → Security → Multi-Factor Authentication → Trusted Devices**.
3. Select **Refresh recovery requests**. Under **Pending Recovery Requests**, select **Review** for your request.
4. Compare all eight fingerprint groups directly on both devices. Never send the fingerprint to support.
5. For an unexpected request or any mismatch, select **Reject**. Otherwise, select **These fingerprints match** on each device.
6. Wait for **New Password** on the recovering device. **Approval submitted** only confirms that the trusted device sent its response.
7. Complete the password reset and check an old message.

If no request appears, check the instance, the account, the device list and the request expiration time. Desktop v0.6.3 pauses **Recovery Circle** setup and recovery. Saved contacts can still appear.

## Before you replace a key

On Self-Hosted v0.6.0 or source `266475e`, **do not tap Upgrade to Argon2id in Mobile**. If the server accepts the request, it removes your copies of channel and DM keys. Keep using your password. [Read the Mobile recovery guide](https://github.com/Concord-Voice/Mobile/wiki/Account-access-and-recovery#before-you-upgrade-a-key-format).

A backup code for sign-in cannot decrypt message history. On Desktop v0.6.3, check these controls.

* During authenticator setup, save the recovery key if Desktop offers one. If setup reports a failure, do not assume a key exists. **Replace recovery key** invalidates the previous key.
* Under **Multi-Factor Authentication**, Desktop can show the recovery key status for accounts with an authenticator or security key. Desktop v0.6.3 disables the separate **Generate Recovery Key** and **Regenerate Recovery Key** buttons.
* At **Encryption keys couldn’t be recovered**, select **Cancel** while you check other recovery options. **Reset and continue** replaces the encryption keys. **Continue with Account Reset** in the forgotten-password flow also leads to a new identity. With either choice, you lose access to previous encrypted messages.

## What support can check

* **No email arrives.** Test delivery to a controlled mailbox. Check the SMTP sender, relay credentials and provider status. Keep passwords, codes, recovery keys and reset links out of tickets.
* **The app requests an update during a password change.** Update Desktop before you retry **Settings → Security → Change Password**. The server can refuse an older client to preserve encrypted link preview settings.
* **Only one group conversation fails.** Check current membership first. Desktop checks membership before it shares a pending key. See [group key rotation](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery#if-one-group-loses-access-after-a-departure).
* **Old messages fail across conversations.** Check whether recovery retained the original account key. The operator cannot reconstruct it from stored ciphertext.
* **After a host restore.** Expect a fresh sign-in. A backup can restore older passwords, registered security keys and trusted-device settings. Reapply known security changes before you reopen access.

## Where unsent drafts went

Save important drafts before you sign out or upgrade. Desktop v0.6.3 encrypts saved drafts on the device. It discards older plaintext drafts when it loads stored drafts. Signing out clears local drafts. A server restore cannot recover them.

## If one group loses access after a departure

On compatible servers, Desktop can rotate the group key when a member has no public key. A failed lookup can still stop rotation. **Rotate Encryption Key** requires the current key.

On Self-Hosted v0.6.0, only the group creator or a group administrator can start a manual key rotation. The group shares a limit of ten successful manual rotations per 24 hours. If the app cannot retrieve the current key, retry after the connection recovers. Repeated rotations cannot restore missing history.

If the last holder of the newest key leaves, v0.6.0 can leave a group unable to send messages. [A later server change](https://github.com/Concord-Voice/Self-Hosted/pull/823) lets a remaining participant establish the next key. This restores the path for new messages. It does not recover old keys.

## If the account says erasure is in progress

**Erasure is irreversible.** Transfer ownership first if a community should continue. **Settings → Account → Danger Zone → Erase account** opens the deletion process. Review every listed server that has other members. If you have not verified your account email, the server requires email confirmation.

If Desktop says **Check your email for a confirmation link**, the server still needs your confirmation. If Desktop signs you out and reports erasure in progress, the server has disabled your account. It will finish the work in the background.

**If Desktop says “Verification is temporarily unavailable. Try again.” after you confirm**, ask the operator to check the account first. [Desktop v0.6.3](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Settings/AccountErasureStepUpDialog.tsx#L47-L50) shows the same message for different HTTP 503 responses. The server can return one of them **after** it deletes your account.

Operators can [check the server response](https://github.com/Concord-Voice/Self-Hosted/wiki/Data-Retention#check-an-account-erasure-request) to confirm the erasure status.

A password reset cannot cancel the job. While the job runs, servers that the account still owns refuse new members. Check storage cleanup and backups separately.

## Server changes after v0.6.0

* The [Recovery Circle setup pause](https://github.com/Concord-Voice/Self-Hosted/pull/817) also applies on the server. It returns `503` with `recovery_circle_paused` for setup or replacement. The API still permits reading and deleting a saved configuration.
* [Recovery polling](https://github.com/Concord-Voice/Self-Hosted/pull/855) requires the bearer token in the authorization header. Update integrations that put a recovery token in the URL.
* [Queued erasure](https://github.com/Concord-Voice/Self-Hosted/pull/845) consumes the email confirmation when the server accepts the job. Do not reuse the link.

## Sources

* [Desktop recovery flow](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Auth/AccountRecovery.tsx) · [Key reset warning](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Auth/KeyRecoveryPrompt.tsx)
* [Recovery settings and trusted devices](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Settings/MFATierSelector.tsx#L1287-L1426) · [Trusted-device recovery](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/design/trusted-device-recovery.md)
* [Password change checks](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/users/handlers.go#L2377-L2397) · [Account erasure](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Settings/AccountErasureSection.tsx)
* [Server erasure responses](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/privacy/handler.go#L282-L344) · [Joins during erasure](https://github.com/Concord-Voice/Self-Hosted/pull/715)
* [Group rotation rules](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/channels/dm_rotation.go)
* [Membership checks](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/services/e2ee/pendingKeyMembership.ts) · [Group key rotation](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/services/e2ee/e2eeService.ts#L2158-L2239)
* [Draft storage](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/stores/chat/draftMessageStore.ts) · [Session reset](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/services/system/resetService.ts)
* [How it works](https://github.com/Concord-Voice/Self-Hosted/wiki/How-It-Works) · [Server threat model](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/threat-model.md)
