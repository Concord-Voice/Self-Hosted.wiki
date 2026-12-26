If you lose the host tonight, which files let your users sign in and open an old attachment? The database is only one part of the answer.

## What to keep

| Part | Where it comes from | Why you need it |
| --- | --- | --- |
| PostgreSQL dump | The wrapper's `backup` command dumps the running application database. | Holds accounts, membership, message ciphertext and references to stored files. |
| Root `.env` | The backup includes a copy named `env`. | Includes service passwords and the TOTP encryption key. |
| Bundled objects | In bundled mode, the backup copies the MinIO volume. | Holds uploaded files. The live copy is crash-consistent. |
| External objects | In BYO S3 mode, arrange backup and recovery with your storage provider. | The wrapper omits external bucket contents. |
| [Optional account-key authority](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-Key-Authority) | Keep the database, credentials and keys separately. | The stack archive excludes the authority database. |
| NATS JetStream | Copy the stopped volume during the same maintenance window. | Voice can require the original stream and ownership records. |
| Database roles and owner files | Record the cluster roles and their attributes. On v0.5.0 and v0.6.0, protect a separate copy of `/etc/concord-db/secrets`. | The database dump excludes cluster roles. The application archive excludes these owner files. |
| TLS and host setup | Keep separate copies. | The archive excludes nginx settings and certificate private keys. |

Use `./infrastructure/deploy/concord-selfhost backup --json` on an existing test installation to make the application archive. Treat that archive as a credential. Keep an encrypted copy off the host. Protect it with access controls independent of the host you plan to recover.

## Prepare for a new host or a rollback

The wrapper archive alone cannot recover a new host. Use the [coordinated recovery procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-backup-restore.md#capturing-a-coordinated-recovery-set) for your release.

1. Suspend writes and scheduled jobs. On v0.6.0, [stop the stack](https://github.com/Concord-Voice/Self-Hosted/wiki/Running-the-Server#stop-for-maintenance) with `./infrastructure/deploy/concord-selfhost stop`. Wait for success. The wrapper retires media before it stops NATS.
2. Verify the project and volume for the NATS container’s `/data` mount. Copy the stopped volume with its ownership and permissions.
3. Keep bundled MinIO stopped. For external storage, verify a matching provider snapshot while writes remain suspended.
4. Start only the existing PostgreSQL container for the dump. Wait for readiness. Run `./infrastructure/deploy/concord-selfhost backup --json` as the deployment user.
5. Verify both the archive and NATS checksums. Keep the matched copies together in encrypted storage away from the host.

If the database requires its original broker state, an empty broker cannot replace it. Keep the application stopped until you have the matching copy. See [restore on a new host](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-backup-restore.md#restoring-onto-a-new-host) for role, storage and broker preparation.

## Rehearse a restore

1. Choose an isolated host with disposable application data. Use a dedicated test bucket for a BYO rehearsal.
2. Match the release and storage mode to the archive. Use the protected environment for that installation.
3. Follow the restore procedure for that release. It replaces database records and, in bundled mode, stored objects.
4. After restore, sign in again. Restore rotates the signing secret, revokes refresh tokens and clears old authorization state.
5. Open an old message with a device that holds the keys. Retrieve an attachment and verify it opens.
6. Review [changes since the backup](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-backup-restore.md#what-a-restore-rolls-back) before you reopen access. Repeat any password resets that the restore reversed. Check removed devices, revoked invites, used backup codes and ownership transfers too. Revoke access that the restore brought back.

The wrapper checks the archive manifest, checksums, release, storage mode and environment before replacing data.

The v0.6.0 [restore check](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/selfhost-backup.sh#L313-L346) compares every byte except the `JWT_SECRET` value. Even a changed comment, line ending or field order can stop a restore. Keep the original file intact.

To use an older backup, return to its release first. If restore stops midway, follow the documented recovery step for that failure. Some failures leave the application stopped until authorization cleanup completes. [Restore procedure and failure handling](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-backup-restore.md)

## Before you return to an older release

The [v0.6.0 upgrade test](https://github.com/Concord-Voice/Self-Hosted/actions/runs/51309501297) took a v0.5.0 backup. Its checks stop short of restoring that backup. The [release guide](https://github.com/Concord-Voice/Self-Hosted/wiki/Server-Release-Guide#why-the-rollback-results-differ) explains why. [Rehearse the return to v0.5.0](https://github.com/Concord-Voice/Self-Hosted/wiki/Verify-and-Update-a-Release#rehearse-recovery-too) on a separate host before relying on it.

* **Returning to v0.5.0 from v0.6.0.** Prepare a fresh database with the prior roles. Restore the matching broker copy and companion files. An in-place import can leave newer tables behind. Both releases use separate database roles. The command `db-roles-rollback` empties the database and does not apply to this pair.
* Rollback can fail at [migration 000259](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/migrations/000259_independent_email_phone_mfa.down.sql). Check for paired email and phone settings, nonzero revisions or saved sign-in preferences. Disabling pairing alone leaves its revision. Keep the compatible server in place if that check fails.
* **Testing later source changes.** A development build can change data that a downgrade cannot recreate. [Migration 000268](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/migrations/000268_dedupe_friendships_and_personal_threads.down.sql) cannot restore duplicate friendships or personal thread flags. This change reached `main` after v0.6.0. Use disposable data for source trials.

## Make a backup you can locate again

Run the command as the deployment user from the existing installation root. The default destination is `./backups`. To choose another destination, use `backup --out DIR --json`. A new destination gets mode `0700`. An existing one must already belong to the deployment user and have mode `0700`.

The wrapper names the output `concord-backup-<UTC time>.tar.gz` and writes it with mode `0600`. Record the archive name, time, storage mode and release identity. An extracted installation uses `VERSION`. A Git checkout uses the commit ID. They are different identities, even for the same release tag.

Do not publish the archive. It contains the root environment and its secrets.

Backup refuses an output directory with 24 matching archives already present. It also requires twice the combined database and bundled-object source size, plus 1 GiB free space. An external bucket does not count toward that estimate. The wrapper never prunes old backups. Move a verified, protected copy to suitable storage before retrying.

## Test the recovery point

**Using the Host Agent?** The v0.6.0 agent and restore command require different owners for `infrastructure/deploy`. Read the [console limits](https://github.com/Concord-Voice/Self-Hosted/wiki/Host-Actions#update-and-restore-limits-in-v060) before you plan a restore. The steps below assume a separate installation under a deployment account.

For a rehearsal, create the backup from an isolated installation with disposable accounts and a dedicated test bucket. That gives you a matching environment without connecting a restored server to live storage.

1. Seed a message and a file. Record whether the intended client can retrieve and decrypt both.
2. [Capture the matching recovery set](#prepare-for-a-new-host-or-a-rollback) while writes remain suspended.
3. Preserve separate provider and authority backups where applicable.
4. On the isolated destination, check the exact release, environment and storage mode before restoring.
5. Check that the deployment user owns `infrastructure/deploy`. The wrapper uses that account to restart the stack.
6. On [v0.5.0](https://github.com/Concord-Voice/Self-Hosted/blob/v0.5.0/docs/runbooks/selfhost-backup-restore.md#restore) and v0.6.0, run `sudo ./infrastructure/deploy/concord-selfhost restore PATH_TO_ARCHIVE --confirm` from the installation root. This replaces data on the destination.
7. After the restart and health check pass, sign in again. Open the original message and file. A server backup cannot replace your [account recovery key](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery).
8. [Test two accounts](https://github.com/Concord-Voice/Self-Hosted/wiki/First-Server-Rehearsal#verify-the-first-users) with a new encrypted message, attachment and call. Record each result separately.

If database restore or session cleanup fails, leave the application stopped. Fix the reported stage and retry the restore before running `up`. If bundled object replacement fails, the database already contains the restored rows. Fix storage and retry the same archive. If Compose teardown fails, check the remaining services. Correct the failure and repeat the restore before startup.

[Failure stages](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-backup-restore.md#when-restore-fails-partway)
