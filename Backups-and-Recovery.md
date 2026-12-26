If you lose the host tonight, which files let your users sign in and open an old attachment? The database is only one part of the answer.

## What to keep

| Part | Where it comes from | Why you need it |
| --- | --- | --- |
| PostgreSQL dump | The wrapper's `backup` command dumps the running application database. | Holds accounts, membership, message ciphertext and references to stored files. |
| Root `.env` | The backup includes a copy named `env`. | Includes service passwords and the TOTP encryption key. |
| Bundled objects | In bundled mode, the backup copies the MinIO volume. | Holds uploaded files. The live copy is crash-consistent. |
| External objects | In BYO S3 mode, arrange backup and recovery with your storage provider. | The wrapper omits external bucket contents. |
| Recovery materials for the optional account-key authority | Separate authority database, credentials, signing keys and recovery keys. | The ordinary stack archive excludes the authority database. Follow the authority's separate custody procedure if you initialize it. |
| NATS JetStream | Copy the stopped NATS volume separately during the same maintenance window. | The database can require the original voice command stream and its ownership records. |
| Database roles and owner files | Record the cluster roles and their attributes. On v0.6.0, protect a separate copy of `/etc/concord-db/secrets`. | The database dump excludes cluster roles. The application archive excludes these owner files. |
| TLS and host setup | Keep separate copies. | The stack archive covers neither the host web server nor the certificate private keys. |

Use `./infrastructure/deploy/concord-selfhost backup --json` on an existing test installation to make the application archive. Treat that archive as a credential. Keep an encrypted copy off the host. Protect it with access controls independent of the host you plan to recover.

## Prepare for a new host or a rollback

The wrapper archive alone cannot recover a new host. Use the [coordinated recovery procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-backup-restore.md#capturing-a-coordinated-recovery-set) for your release.

1. Suspend writes and scheduled jobs. Use the installed release’s shutdown sequence so media retirement finishes before NATS stops.
2. Verify the project and volume for the NATS container’s `/data` mount. Copy the stopped volume with its ownership and permissions.
3. Keep bundled MinIO stopped. For external storage, verify a matching provider snapshot while writes remain suspended.
4. Start only the existing PostgreSQL container for the dump if necessary. Wait for readiness before you run `backup`.
5. Verify both the archive and NATS checksums. Keep the matched copies together in encrypted storage away from the host.

If the database requires its original broker state, an empty broker cannot replace it. Keep the application stopped until you have the matching copy. See [restore on a new host](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-backup-restore.md#restoring-onto-a-new-host) for role, storage and broker preparation.

## Rehearse a restore

1. Choose an isolated host with disposable application data. Use a dedicated test bucket for a BYO rehearsal.
2. Match the release and storage mode to the archive. Use the protected environment for that installation.
3. Follow the restore procedure for that release. It replaces database records and, in bundled mode, stored objects.
4. After restore, sign in again. Restore rotates the signing secret, revokes refresh tokens and clears old authorization state.
5. Open an old message with a device that holds the keys. Retrieve an attachment and verify it opens.
6. Review account security changes since the backup. Revoke credentials that became valid again. Repeat any password resets that the restore reversed.

The wrapper checks the archive manifest, checksums, release, storage mode and environment before replacing data. For a v0.6.0 backup, all environment values except `JWT_SECRET` must match. To use an older backup, return to its release first. If restore stops midway, follow the documented recovery step for that failure. Some failures leave the application stopped until authorization cleanup completes. [Restore procedure and failure handling](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-backup-restore.md)

The updater for a Git checkout and the archive update procedure have different prerequisites. Use the procedure for your installation and release pair. [Archive update and recovery](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-archive-update.md)

## Make a backup you can locate again

Run the command as the deployment user from the existing installation root. The default destination is `./backups`. To choose another destination, use `backup --out DIR --json`. A new destination gets mode `0700`. An existing one must already belong to the deployment user and have mode `0700`.

The wrapper names the output `concord-backup-<UTC time>.tar.gz` and writes it with mode `0600`. Keep the successful archive name, time, storage mode and release identity with the backup record. Do not publish the archive. It contains the root environment and its secrets.

Backup refuses an output directory with 24 matching archives already present. It also requires twice the combined database and bundled-object source size, plus 1 GiB free space. An external bucket does not count toward that estimate. The wrapper never prunes old backups. Move a verified, protected copy to suitable storage before retrying.

## Test the recovery point

For a rehearsal, create the backup from an isolated installation with disposable accounts and a dedicated test bucket. That gives you a matching environment without connecting a restored server to live storage.

1. Seed a message and a file. Record whether the intended client can retrieve and decrypt both.
2. [Capture the matching recovery set](#prepare-for-a-new-host-or-a-rollback) while writes remain suspended.
3. Preserve separate provider and authority backups where applicable.
4. On the isolated destination, check the exact release, environment and storage mode before restoring.
5. Check that the deployment user owns `infrastructure/deploy`. The wrapper uses that account to restart the stack.
6. On v0.6.0, run `sudo ./infrastructure/deploy/concord-selfhost restore PATH_TO_ARCHIVE --confirm` from the installation root. This replaces data on the destination.
7. After the restart and health check pass, sign in again. Open the original message and file.
8. [Test two accounts](https://github.com/Concord-Voice/Self-Hosted/wiki/First-Server-Rehearsal#verify-the-first-users) with a new encrypted message, attachment and call. Record each result separately.

If database restore or session cleanup fails, leave the application stopped. Fix the reported stage before retrying the restore. If bundled object replacement fails, the database may already contain the restored rows. Fix storage and retry the same archive. Avoid opening the application against mismatched data. [Failure stages](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-backup-restore.md#when-restore-fails-partway)
