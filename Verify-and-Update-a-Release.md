Two downloads with the same version label can come from different builds. Record the source commit, build attempt and archive digest before you touch an installation.

## Identify a release

Start at the official [Self-Hosted Releases](https://github.com/Concord-Voice/Self-Hosted/releases) page. Check the publication and acceptance status for your host, storage mode and ingress setup. The build workflow accepts stable versions and `X.Y.Z-beta.N` candidates. The release team publishes each approved beta as a prerelease. A tag or a draft can exist before any supported install.

| File | What to check |
| --- | --- |
| `concord-selfhost-<version>.tar.gz` | The package for the exact version. Record its SHA-256 and compare it after transfer. |
| `selfhost-manifest.json` | Records the tag, source commit and tracked file inventory. Compare its identity to the release record. |
| `SHA256SUMS` | Covers the archive and manifest. Its own provenance needs verification too. |
| `concord-selfhost-v<version>.cdx.json` | The current pipeline includes this CycloneDX dependency inventory. Its npm and Go coverage has defined limits. The published v0.3.0 asset set predates this four-file contract. |

Choose the [server release and upgrade path](https://github.com/Concord-Voice/Self-Hosted/wiki/Server-Release-Guide). Use the release assets above. GitHub’s automatic source archives omit the release inventory.

## Verify a candidate before extraction

Use a verification machine with Git, the GitHub CLI, Python 3, tar and jq. Work in a separate private directory for each version. Get the full tagged commit and official build attempt URL from the release record. Verify each asset present in the selected release contract.

For [v0.6.0](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.6.0), start in an empty private directory. Sign in to GitHub CLI and use Bash. These values identify the [official build](https://github.com/Concord-Voice/Self-Hosted/actions/runs/51309164648/attempts/1). The separate [acceptance run](https://github.com/Concord-Voice/Self-Hosted/actions/runs/51309501297) tested its output.

```bash
set -euo pipefail
umask 077
repo=Concord-Voice/Self-Hosted
tag=v0.6.0
source_sha=5eefd3bf4045c4cca03857f94678a71d76f77b54
build_invocation=https://github.com/Concord-Voice/Self-Hosted/actions/runs/51309164648/attempts/1
gh release download "$tag" --repo "$repo" \
  --pattern concord-selfhost-0.6.0.tar.gz --pattern selfhost-manifest.json \
  --pattern SHA256SUMS --pattern concord-selfhost-v0.6.0.cdx.json
```

Run the checks below in the same shell. For another four-file release, use its own assets, tag, source commit and build attempt. Include the full `/attempts/<number>` suffix.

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

Use an independently trusted Self-Hosted checkout for the inventory verifier. That checkout must contain the selected commit. In the same shell, replace the example path with the path to your trusted checkout.

```bash
trusted_checkout=/path/to/trusted/Self-Hosted
git -C "$trusted_checkout" cat-file -e "$source_sha^{commit}"
source_tree=$(mktemp -d)
git -C "$trusted_checkout" archive --format=tar "$source_sha" | tar -xf - -C "$source_tree"
python3 "$trusted_checkout/scripts/release/selfhost-bundle.py" verify \
  --public-tree "$source_tree" --archive "$archive" \
  --manifest selfhost-manifest.json --sums SHA256SUMS
```

For v0.6.0, compare the archive SHA-256 with `c7c01dedad0cda77f752dd20c03fcc1ae80e0f088744e2399381cc91859ec19d`. Use `sha256sum "$archive"` on Linux. [Published build details](https://github.com/Concord-Voice/Self-Hosted/blob/1e4224f73123c30758c54541954b072147e7e019/docs/runbooks/selfhost-quickstart.md)

The verifier checks packaged paths, modes and bytes against the source tree. Keep the tagged commit, archive digest and build identity together. Stop if any file fails verification. [Release build and SBOM](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-release.md)

## Before you move to Self-Hosted v0.6.0

| Check | What to do |
| --- | --- |
| Desktop versions | [Update clients](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Updates) older than 0.4.4 first. They cannot send channel or conversation encryption keys on this server release. Check any higher [minimum client version](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features) you set. |
| Attachment size | Use the release’s `docker-compose.yml` with its images. The old file passes `26214400`, which now limits files to 25 MiB. Leave `UPLOAD_MAX_SIZE` unset for 1 GiB or set a whole number of bytes from `1048576` to `4294967296`. Other values prevent startup. |
| Database roles | v0.5.0 already has separate runtime and owner roles. Keep the existing owner files and runtime password. The one-time transition applies when you cross migrations 000229 and 000230. |

Read the [v0.6.0 update notes](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-quickstart.md#updating). Check [Desktop file limits](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Messages-and-Uploads).

## Rehearse an archive update

Use a disposable installation with real test records and at least one stored file. Select an exact prior and target version. Check that the release guide covers their schema and configuration changes. The basic archive procedure covers its documented installation profile. An optional Host Agent or account-key authority needs its own reviewed update and recovery path.

If you use Certbot, check whether the coturn image changes. If it does, [prepare the renewal hook](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-archive-update.md#prepare-the-maintenance-window) before the switch. Pause renewals and preserve the prior hook. Follow the release procedure to verify delivery before resuming renewals.

1. Verify both versions. Preserve both archives and the prior configuration on protected storage.
2. Record the physical installation path, Compose project, named volumes, active vhost, certificate setup and baseline health.
3. Stage the target privately on the same filesystem. Review the nginx site and any required setting changes. Leave the original files intact.
4. Suspend writes and scheduled changes. [Capture the prior recovery set](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery#prepare-for-a-new-host-or-a-rollback) before you switch versions.
5. Follow the [archive switch procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-archive-update.md#switch-the-install). Copy the protected environment file into the staged tree after the backup. Stop the remaining services. Confirm that the old containers are gone and the named volumes remain. From outside both trees, move the target to the original installation path.
6. If you cross the database role migrations, run `sudo ./infrastructure/deploy/selfhost-db-roles.sh init-secrets` from the new installation root. Protect the original environment copy it creates until the rollback window closes. Keep `/etc/concord-db/secrets` for the life of the installation.
7. Validate any changed nginx site before reloading it. From the original path, run the target wrapper’s `up` and `status --json` as the deployment user. If the Certbot hook needs replacement, [complete it now](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates#an-archive-changes-the-coturn-image). Then run `health --json`.
8. Verify the project, volumes and external access. Open the original test message and attachment.
9. [Test two accounts](https://github.com/Concord-Voice/Self-Hosted/wiki/First-Server-Rehearsal#verify-the-first-users) with a new message, file and call before resuming community traffic.

Starting the target inside its versioned staging directory can select a different Compose project. An empty server after an update can mean the new project opened fresh volumes. Check the recorded project and volume names before writing data.

## Rehearse recovery too

The [release guide](https://github.com/Concord-Voice/Self-Hosted/wiki/Server-Release-Guide#what-the-release-tests-covered) summarizes the recorded checks. GitHub requires sign-in for artifact downloads. The reports expire even if the run pages remain available.

### From v0.5.0 to v0.6.0

[Run 51309501297](https://github.com/Concord-Voice/Self-Hosted/actions/runs/51309501297) records a backup, archive switch, data retention and a repeat start. Its [upgrade report](https://github.com/Concord-Voice/Self-Hosted/actions/runs/51309501297/artifacts/17656016359) expires January 22, 2027 (UTC). It contains no rollback result. Both releases already use separate database roles. The [test skips that rollback](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/tests/selfhost-acceptance.py#L2962-L2966) for this pair. Do not run `db-roles-rollback` to return to v0.5.0.

1. Stop writes and close ingress. Preserve the target data separately if anyone wrote to it after the backup.
2. Follow [recovery after schema changes](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-archive-update.md#migration-bearing-recovery). Prepare the verified prior release with a fresh database and the matching roles.
3. Recover the matching NATS volume, objects, certificates and host configuration. Use the [prior release’s restore procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.5.0/docs/runbooks/selfhost-backup-restore.md#restore) with its own backup.
4. Verify the prior schema, health and external access. Sign in again and repeat the message, file and call tests.

### From v0.4.0 to v0.5.0

[Run 50383033329](https://github.com/Concord-Voice/Self-Hosted/actions/runs/50383033329) includes a rollback to v0.4.0. Its [upgrade report](https://github.com/Concord-Voice/Self-Hosted/actions/runs/50383033329/artifacts/17269236574) expires January 17, 2027 (UTC). That pair crosses the database role change. Its [role rollback procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.5.0/docs/runbooks/selfhost-backup-restore.md#roll-back) empties the database. Verify the prior recovery set before you start. Keep the newer release files until the procedure tells you to switch.

The `concord-selfhost update --to TAG --confirm` command requires a Git checkout and a trusted signed tag. The v0.6.0 signer list has no keys, so that updater stays disabled. Use the verified archive procedure. [Git updater requirements](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-backup-restore.md#updating-to-a-release-tag)

## When the release changes a container image

The self-host stack builds from pinned inputs. A media service rebuild can use a builder image with the native toolchain and a separate runtime image. A change to the bundled object-store image affects the storage component, even if the application version looks familiar.

For an operator rehearsal, keep the pins in the verified archive. Record the release and installed image identities before the update. Test a call after a media build change. For bundled storage, test an existing attachment and a fresh upload after a storage image change.

Maintainers can review the [buildtools base](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/refresh-buildtools-base.md) and the [MinIO image](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/refresh-minio-image.md). A rebuilt dependency still needs the exact release verification and operator checks above.
