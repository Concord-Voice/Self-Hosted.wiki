Use [Self-Hosted v0.6.0](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.6.0) for the December 23, 2026 release. Start with the archive on the release page. The source tree, a development tag and an older draft can contain different files.

## Choose a starting point

| Your installation | What to do first |
| --- | --- |
| Fresh host | [Verify the four release files](https://github.com/Concord-Voice/Self-Hosted/wiki/Verify-and-Update-a-Release). Then [rehearse installation](https://github.com/Concord-Voice/Self-Hosted/wiki/First-Server-Rehearsal) with two test accounts. |
| v0.5.0 | Check Desktop versions and the attachment limit below. Rehearse recovery to v0.5.0 with your own backup before scheduling the change. |
| v0.4.0 | Review the [voice permission changes](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation) and the [database role change](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets#credentials-the-installer-generates). The published tests covered v0.4.0 → v0.5.0 and v0.5.0 → v0.6.0 separately. |
| v0.3.0, a draft or a source checkout | Identify the actual source and archive. Keep the original installation intact. Rehearse the exact upgrade and recovery on a disposable host. The results below do not establish a direct upgrade from these builds. |

## Identify the published archive

| Release | Published | Source commit | Build run |
| --- | --- | --- | --- |
| [v0.6.0](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.6.0) | December 23, 2026 | [`5eefd3bf4`](https://github.com/Concord-Voice/Self-Hosted/commit/5eefd3bf4045c4cca03857f94678a71d76f77b54) | [51309164648](https://github.com/Concord-Voice/Self-Hosted/actions/runs/51309164648/attempts/1) |
| [v0.5.0](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.5.0) | December 18, 2026 | [`1ca4cab3d`](https://github.com/Concord-Voice/Self-Hosted/commit/1ca4cab3d037b59a407af2fdeb60cab767f9c752) | [50178313824](https://github.com/Concord-Voice/Self-Hosted/actions/runs/50178313824/attempts/1) |
| [v0.4.0](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.4.0) | December 2, 2026 | [`1cc260555`](https://github.com/Concord-Voice/Self-Hosted/commit/1cc26055545ff8d9d50b6e245a01c03069db10cc) | [46990342695](https://github.com/Concord-Voice/Self-Hosted/actions/runs/46990342695/attempts/1) |

Use the full commit ID for verification. If your v0.4.0 copy points to `6a7dd8f`, it came from the [earlier draft](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docs/runbooks/selfhost-release.md#historical-v040-draft-hold). The v0.4.1 and v0.4.1-beta.1 tags also lack a published release in this sequence.

## Before moving to v0.6.0

1. [Update Desktop](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Updates) on computers running a version before 0.4.4. Those builds cannot send channel or conversation encryption keys on v0.6.0.
2. Review [UPLOAD_MAX_SIZE](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets#attachment-size). Use the matching Compose file. The older file can impose a 25 MiB limit.
3. Save a [coordinated recovery set](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery). Include the matching NATS data and external storage if applicable.
4. Rehearse the [archive switch and recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Verify-and-Update-a-Release). Check old records and a new message, attachment and call on both versions.

## What the release tests covered

The following checks ran on disposable Ubuntu guests. A pass covers the checks recorded for that version pair.

| Test | Recorded result |
| --- | --- |
| Fresh v0.6.0 | [31 checks passed](https://github.com/Concord-Voice/Self-Hosted/actions/runs/51309501297). They include local TLS delivery, port bindings, runtime database permissions, restart and volume retention. |
| v0.5.0 to v0.6.0 | [24 checks passed](https://github.com/Concord-Voice/Self-Hosted/actions/runs/51309501297). They include a backup, archive switch, startup, retained data and a repeat setup check. **Rollback and restore to v0.5.0 remain unverified by this run.** |
| v0.4.0 to v0.5.0 | [24 upgrade checks passed](https://github.com/Concord-Voice/Self-Hosted/actions/runs/50383033329), including an explicit `upgrade/rollback` result for the return to v0.4.0. |

To check the counts, open the acceptance run in the table. Sign in to GitHub to download its report while available. In `evidence.json`, check `tag`, `previous_tag` for upgrades, and each entry under `checks`. The reports expire. Keep a copy with your rehearsal notes.

### Why the rollback results differ

The [release summary](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docs/runbooks/selfhost-release.md#v060-acceptance) describes a rollback to v0.5.0. The v0.6.0 upgrade report in artifact `17656016359` records `render/db_role_secrets` and `upgrade/rerun_unchanged`, with no `upgrade/rollback` result. The [test skips that rollback](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/tests/selfhost-acceptance.py#L2961-L2966) if the previous release uses separate database roles. Both versions use them.

Do not use the database-role rollback command as a general downgrade. Rehearse the specific restore procedure with the release that created the backup.

### Checks for your own host

Before admitting users, verify public DNS, HTTPS, certificate renewal and SMTP with your own hostname. Check the [voice and TURN paths](https://github.com/Concord-Voice/Self-Hosted/wiki/Voice-and-TURN-Checks) from separate networks. Include client certificate trust and two-way audio. Check your storage provider separately if you use an external bucket. The guest tests report public checks as `UNVERIFIED`. [Public-host checklist](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docs/runbooks/selfhost-public-acceptance.md#manual-public-host-lane)

## After the published release

The [December 26 source](https://github.com/Concord-Voice/Self-Hosted/commit/266475e3196d59e73f2a97813811b9705eeb1e8a) adds features and changes some API behavior. For phones, check the [Mobile registration limits](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features#desktop-works-but-mobile-cannot-connect). Check the [client compatibility guide](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features) before you expect passkeys, backup email or live DM call updates. [Member activity and pruning](https://github.com/Concord-Voice/Self-Hosted/wiki/Member-Activity-and-Pruning) also requires newer server and client support.
