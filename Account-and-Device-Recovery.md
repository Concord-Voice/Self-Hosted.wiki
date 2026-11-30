Before helping someone reset an account, ask which access they still have. A full server backup and an account recovery key solve different problems.

| Situation | What the user needs | Result |
| --- | --- | --- |
| New sign-in on the same self-hosted instance | The account credentials and any required second factor | The client signs in to that instance and can use its encrypted account material. |
| Password reset with a recovery key | Access to the reset flow and the saved recovery key | The client can retain the existing account identity when it rewraps the private key. |
| Trusted-device recovery v2 | A compatible client and a signed-in device already designated as trusted | Both devices confirm the exchange before the requester imports the original account key. |
| Explicit destructive reset | The account's supported reset flow and the user's informed consent to replace the identity | The old encrypted history can become unreadable. Explain this before the user chooses it. |
| The host failed | A matching application backup, object storage and protected host configuration | The operator restores service. Each user still needs the key material required to read their history. |

## Compare the two devices

This describes the trusted-device v2 implementation. Check the installed client versions before promising that the workflow is available on a particular device.

1. On the recovering device, start the recovery request for the correct server and account.
2. On the designated signed-in device, review that request. Review starts the offer.
3. Compare every fingerprint group directly between the two devices. Use a trusted channel independent of the recovery relay.
4. If every group matches, confirm the match on each device. If anything differs, reject the request.
5. On the recovering device, wait for the account key to arrive and import. Approval on the other device confirms submission only.
6. Complete the password-reset flow. The client rewraps the original account key under the new password and existing sessions lose their credentials.
7. Sign in again and open an old message. This checks recovery of the original key.

Recovery Circle share release is paused in this implementation. Its saved configuration can remain visible. Do not direct users to it as an active fallback. [Trusted-device design and limitations](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/design/trusted-device-recovery.md)

## What support can check

* **No email.** Test delivery to a controlled inbox. Check the SMTP sender, relay credentials and provider status. Keep reset links and codes out of support tickets.
* **No request on a signed-in device.** Confirm it is the designated trusted device, on the same instance and account. Confirm the request is still current.
* **The account signs in but old messages do not open.** Establish whether recovery retained the original account key. A new identity cannot recreate a lost conversation key.
* **After a host restore.** Expect a fresh sign-in. Restore invalidates sessions. It can also restore older passwords, registered security keys and trusted-device settings from the backup. Reapply known security changes before reopening access.

The operator can deliver account mail, check service health and restore the server. The normal server stores wrapped key material and message ciphertext. It cannot read an old conversation for the user. [How it works](https://github.com/Concord-Voice/Self-Hosted/wiki/How-It-Works) · [Backups and recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery) · [Self-Hosted threat model](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/threat-model.md)
