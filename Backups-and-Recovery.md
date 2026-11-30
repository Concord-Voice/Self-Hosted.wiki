If you lose the host tonight, which files let your users sign in and open an old attachment? The database is only one part of the answer.

## What to keep

| Part | Where it comes from | Why you need it |
| --- | --- | --- |
| PostgreSQL dump | The wrapper's `backup` command dumps the running application database. | Holds accounts, membership, message ciphertext and references to stored files. |
| Root `.env` | The backup includes a copy named `env`. | Includes service passwords and the TOTP encryption key. |
| Bundled objects | In bundled mode, the backup copies the MinIO volume. | Holds uploaded files. The live copy is crash-consistent. |
| External objects | In BYO S3 mode, arrange backup and recovery with your storage provider. | The wrapper omits external bucket contents. |
| Recovery materials for the optional account-key authority | Separate authority database, credentials, signing keys and recovery keys. | The ordinary stack archive excludes the authority database. Follow the authority's separate custody procedure if you initialize it. |
| TLS and host setup | Keep separate copies. | The stack archive covers neither the host web server nor the certificate private keys. |

Use `./infrastructure/deploy/concord-selfhost backup --json` on an existing test installation to make the application archive. Treat that archive as a credential. Keep an encrypted copy off the host. Protect it with access controls independent of the host you plan to recover.

## Rehearse a restore

1. Choose an isolated host with disposable application data. Use a dedicated test bucket for a BYO rehearsal.
2. Match the release and storage mode to the archive. Use the protected environment for that installation.
3. Follow the restore procedure for that release. It replaces database records and, in bundled mode, stored objects.
4. After restore, sign in again. Restore rotates the signing secret, revokes refresh tokens and clears old authorization state.
5. Open an old message with a device that holds the keys. Retrieve an attachment and verify it opens.
6. Review account security changes since the backup. Reapply revoked credentials, password changes or other changes that the restore reversed.

The wrapper checks the archive manifest, checksums, release, storage mode and environment before replacing data. All environment values except `JWT_SECRET` must match. If restore stops midway, follow the documented recovery step for that failure. Some failures leave the application stopped until authorization cleanup completes. [Restore procedure and failure handling](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-backup-restore.md)

The updater for a Git checkout and the archive update procedure have different prerequisites. Use the procedure for your installation and release pair. [Archive update and recovery](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-archive-update.md)

## Make a backup you can locate again

Run the command as the deployment user from the existing installation root. The default destination is `./backups`. To choose another destination, use `backup --out DIR --json`. A new destination gets mode `0700`. An existing one must already belong to the deployment user and have mode `0700`.

The wrapper names the output `concord-backup-<UTC time>.tar.gz` and writes it with mode `0600`. Keep the successful archive name, time, storage mode and release identity with the backup record. Do not publish the archive. It contains the root environment and its secrets.

Backup refuses an output directory with 24 matching archives already present. It also requires twice the combined database and bundled-object source size, plus 1 GiB free space. An external bucket does not count toward that estimate. The wrapper never prunes old backups. Move a verified, protected copy to suitable storage before retrying.

## Test the recovery point

For a rehearsal, create the backup from an isolated installation with disposable accounts and a dedicated test bucket. That gives you a matching environment without connecting a restored server to live storage.

1. Seed a message and a file. Record whether the intended client can retrieve and decrypt both.
2. Pause application writes during the backup window. Keep the database and storage services available for the copy.
3. Verify the archive and keep an encrypted copy off the host. Retain any separate provider and authority backups.
4. On the isolated destination, check the exact release, environment and storage mode before restoring.
5. From its installation root, run `./infrastructure/deploy/concord-selfhost restore PATH_TO_ARCHIVE --confirm` only when ready to replace its state.
6. After the guarded restart passes, sign in again and repeat the same message and file checks. Record the outcome for each.

If database restore or session cleanup fails, leave the application stopped. Fix the reported stage before retrying the restore. If bundled object replacement fails, the database may already contain the restored rows. Fix storage and retry the same archive. Avoid opening the application against mismatched data. [Failure stages](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-backup-restore.md#when-restore-fails-partway)
