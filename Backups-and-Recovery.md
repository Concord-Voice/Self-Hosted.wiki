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

1. Choose an isolated host. Keep it separate from the live database, bucket and client traffic.
2. Match the release and storage mode to the archive. Use the protected environment for that installation.
3. Follow the restore procedure for that release. It replaces database records and, in bundled mode, stored objects.
4. After restore, sign in again. Restore rotates the signing secret, revokes refresh tokens and clears old authorization state.
5. Open an old message with a device that holds the keys. Retrieve an attachment and verify it opens.
6. Review account security changes since the backup. Reapply revoked credentials, password changes or other changes that the restore reversed.

The wrapper checks the archive manifest, checksums, release, storage mode and environment before replacing data. All environment values except `JWT_SECRET` must match. If restore stops midway, follow the documented recovery step for that failure. Some failures leave the application stopped until authorization cleanup completes. [Restore procedure and failure handling](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-backup-restore.md)

The updater for a Git checkout and the archive update procedure have different prerequisites. Use the procedure for your installation and release pair. [Archive update and recovery](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-archive-update.md)
