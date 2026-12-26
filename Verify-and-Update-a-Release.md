Two downloads with the same version label can come from different builds. Record the source commit, build attempt and archive digest before you touch an installation.

## Identify a release

Start at the official [Self-Hosted Releases](https://github.com/Concord-Voice/Self-Hosted/releases) page. Check the publication and acceptance status for your host, storage mode and ingress setup. The build workflow accepts stable versions and `X.Y.Z-beta.N` candidates. The release team publishes each approved beta as a prerelease. A tag or a draft can exist before any supported install.

| File | What to check |
| --- | --- |
| `concord-selfhost-<version>.tar.gz` | The package for the exact version. Record its SHA-256 and compare it after transfer. |
| `selfhost-manifest.json` | Records the tag, source commit and tracked file inventory. Compare its identity to the release record. |
| `SHA256SUMS` | Covers the archive and manifest. Its own provenance needs verification too. |
| `concord-selfhost-v<version>.cdx.json` | The current pipeline includes this CycloneDX dependency inventory. Its npm and Go coverage has defined limits. The published v0.3.0 asset set predates this four-file contract. |

## Verify a candidate before extraction

Use a verification machine with Git, the GitHub CLI, Python 3 and jq. Work in a separate private directory for each version. Get the full tagged commit and official build attempt URL from the release record. Verify each asset present in the selected release contract.

For a current four-file candidate, run this from its asset directory in Bash. Set `tag`, `source_sha` and `build_invocation` from the release record. Include the full `/attempts/<number>` suffix in the build URL.

```bash
set -euo pipefail
repo=Concord-Voice/Self-Hosted
archive="concord-selfhost-${tag#v}.tar.gz"
for file in "$archive" selfhost-manifest.json SHA256SUMS "concord-selfhost-$tag.cdx.json"
do
  gh attestation verify "$file" --repo "$repo" \
    --signer-workflow "$repo/.github/workflows/release.yml" \
    --source-ref "refs/tags/$tag" --source-digest "$source_sha" --format json |
    jq -e --arg run "$build_invocation" \
      'any(.[]; .verificationResult.statement.predicate.runDetails.metadata.invocationId == $run)' >/dev/null
done
jq -e --arg tag "$tag" --arg sha "$source_sha" \
  '.tag == $tag and .source_sha == $sha' selfhost-manifest.json >/dev/null
```

Use an independently trusted Self-Hosted checkout for the inventory verifier. Set `trusted_checkout` to its path. That checkout must contain the selected commit. Run the following in the same shell.

```bash
source_tree=$(mktemp -d)
git -C "$trusted_checkout" archive "$source_sha" | tar -xf - -C "$source_tree"
python3 "$trusted_checkout/scripts/release/selfhost-bundle.py" verify \
  --public-tree "$source_tree" --archive "$archive" \
  --manifest selfhost-manifest.json --sums SHA256SUMS
```

The verifier checks packaged paths, modes and bytes against the source tree. Keep the tagged commit, archive digest and build identity together. Stop if any file fails verification. [Release build and SBOM](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-release.md)

## Before you move to Self-Hosted v0.6.0

| Check | What to do |
| --- | --- |
| Desktop versions | [Update clients](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Updates) older than 0.4.4 first. They cannot send channel or conversation encryption keys on this server release. Check any higher [minimum client version](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features) you set. |
| Attachment size | Use the release’s `docker-compose.yml` with its images. The old file passes `26214400`, which now limits files to 25 MiB. Leave `UPLOAD_MAX_SIZE` unset for 1 GiB or set a whole number of bytes from `1048576` to `4294967296`. Other values prevent startup. |
| Database roles | If the update crosses migrations 000229 and 000230, plan for a root command before startup. Keep a matching database backup and NATS volume copy from the prior release. |

Read the [v0.6.0 update notes](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-quickstart.md#updating). Check [Desktop file limits](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Messages-and-Uploads).

## Rehearse an archive update

Use a disposable installation with real test records and at least one stored file. Select an exact prior and target version. Check that the release guide covers their schema and configuration changes. The basic archive procedure covers its documented installation profile. An optional Host Agent or account-key authority needs its own reviewed update and recovery path.

1. Verify both versions. Preserve both archives and the prior configuration on protected storage.
2. Record the physical installation path, Compose project, named volumes, active vhost, certificate setup and baseline health.
3. Stage the target privately on the same filesystem. Prepare the target's root environment and reviewed vhost. Keep the prior files intact.
4. Suspend writes and scheduled changes. [Capture the prior recovery set](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery#prepare-for-a-new-host-or-a-rollback) before you switch versions.
5. Follow the [archive switch procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-archive-update.md#switch-the-install) up to the directory swap. Preserve the named volumes. Move the verified target to the original installation path.
6. If you cross the database role migrations, run `sudo ./infrastructure/deploy/selfhost-db-roles.sh init-secrets` from the new installation root. Protect the original environment copy it creates until the rollback window closes. Keep `/etc/concord-db/secrets` for the life of the installation.
7. Validate any changed nginx site before reloading it. As the deployment user, run the target wrapper’s `up`, `status --json` and `health --json` from the original path.
8. Verify the project, volumes and external access. Open the original test message and attachment.
9. [Test two accounts](https://github.com/Concord-Voice/Self-Hosted/wiki/First-Server-Rehearsal#verify-the-first-users) with a new message, file and call before resuming community traffic.

Starting the target inside its versioned staging directory can select a different Compose project. An empty server after an update can mean the new project opened fresh volumes. Check the recorded project and volume names before writing data.

## Rehearse recovery too

Stop writes on the target. A rollback discards changes made since the recovery point. If you crossed the database role migrations, keep the target files in place. Follow the [role rollback procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-backup-restore.md#roll-back) first. Its rollback command empties the database. Verify the prior archive, configuration and stopped NATS copy first.

Use the prior release’s restore procedure with its matching backup and broker state. Restore the original installation path and vhost. Sign in again and repeat the readback and external connection checks.

A database restore can leave objects introduced by newer migrations. Test the actual schema changes for this release pair. A previous binary starting once does not establish that it can operate on the recovered data. Keep the service closed if recovery fails. [Backups and recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery) · [Detailed archive switch and recovery](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-archive-update.md)

The `concord-selfhost update --to TAG` command requires a Git checkout and a trusted signed tag. The v0.6.0 signer list has no keys, so that updater stays disabled. Use the verified archive procedure. [Git updater requirements](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-backup-restore.md#updating-to-a-release-tag)

## When the release changes a container image

The self-host stack builds from pinned inputs. A media service rebuild can use a builder image with the native toolchain and a separate runtime image. A change to the bundled object-store image affects the storage component, even if the application version looks familiar.

For an operator rehearsal, keep the pins in the verified archive. Record the release and installed image identities before the update. Test a call after a media build change. For bundled storage, test an existing attachment and a fresh upload after a storage image change.

For maintainers rebuilding these dependencies, the project has separate procedures for the [buildtools base](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/refresh-buildtools-base.md) and the [MinIO image](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/refresh-minio-image.md). A rebuilt dependency still needs the exact release verification and operator checks above.
