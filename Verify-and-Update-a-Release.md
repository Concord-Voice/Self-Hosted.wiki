Two downloads with the same version label can come from different builds. Record the source commit, build attempt and archive digest before you touch an installation.

## Identify a release

Start at the official [Self-Hosted Releases](https://github.com/Concord-Voice/Self-Hosted/releases) page. Check the publication and acceptance status for your host, storage mode and ingress setup. The build workflow accepts stable versions and `X.Y.Z-beta.N` candidates. The release team publishes a beta as a prerelease after its publication checks. A tag or a draft can exist before any supported install.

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

## Rehearse an archive update

Use a disposable installation with real test records and at least one stored file. Select an exact prior and target version. Check that the release guide covers their schema and configuration changes. The basic archive procedure covers its documented installation profile. An optional Host Agent or account-key authority needs its own reviewed update and recovery path.

1. Verify both versions. Preserve both archives and the prior configuration on protected storage.
2. Record the physical installation path, Compose project, named volumes, active vhost, certificate setup and baseline health.
3. Stage the target privately on the same filesystem. Prepare the target's root environment and reviewed vhost. Keep the prior files intact.
4. Suspend writes and scheduled changes. Leave PostgreSQL and storage running while the prior wrapper takes the backup.
5. Verify the backup privately. For BYO S3, verify a matching provider backup as well.
6. Follow the release pair's switch procedure. Stop the prior stack with its own wrapper. Preserve the named volumes. Move the verified target to the original installation path.
7. Validate any changed nginx site before reloading it. Run the target wrapper's `up`, `status --json` and `health --json` from the original path.
8. Verify the active project and data volumes. Read the old test records, open the attachment and check external ingress before allowing writes.

Starting the target inside its versioned staging directory can select a different Compose project. An empty server after an update can mean the new project opened fresh volumes. Check the recorded project and volume names before writing data.

## Rehearse recovery too

Quiesce the target. Restore the prior tree and vhost at the original installation path. If the target touched persistent state, use the matching prior backup and the prior release's restore procedure. Restore rotates the signing secret. Sign in again and repeat the readback and ingress checks.

A database restore can leave objects introduced by newer migrations. Test the actual schema changes for this release pair. A previous binary starting once does not establish that it can operate on the recovered data. Keep the service closed if recovery fails. [Backups and recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery) · [Detailed archive switch and recovery](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-archive-update.md)

The separate `concord-selfhost update --to TAG` command requires a Git checkout and a trusted signed tag. The official v0.4.0 draft contains an empty signer list. Running that command inside its extracted archive cannot update it. [Release status](https://github.com/Concord-Voice/Self-Hosted/wiki/Home#release-status)

## When the release changes a container image

The self-host stack builds from pinned inputs. A media service rebuild can use a builder image with the native toolchain and a separate runtime image. A change to the bundled object-store image affects the storage component, even if the application version looks familiar.

For an operator rehearsal, keep the pins in the verified archive. Record the release and installed image identities before the update. Test a call after a media build change. For bundled storage, test an existing attachment and a fresh upload after a storage image change.

For maintainers rebuilding these dependencies, the project has separate procedures for the [buildtools base](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/refresh-buildtools-base.md) and the [MinIO image](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/refresh-minio-image.md). A rebuilt dependency still needs the exact release verification and operator checks above.
