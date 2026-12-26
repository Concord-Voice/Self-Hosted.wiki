**Most installations can skip this setup.** The optional authority keeps a separate record of account keys. It has its own database, signing keys and recovery procedure. For a forgotten password, use [Account and device recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery).

These instructions cover [Self-Hosted v0.6.0](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.6.0). The last section identifies later server changes.

## Choose the right operation

| Current state | Next step |
| --- | --- |
| Standard installation without an authority | Leave all four client settings below unset. |
| No authority and no accounts | Use `authority init`. This permanently records an empty starting population. |
| No authority and at least one account | Use `authority upgrade`. It prepares an authority but leaves the existing account population unsealed. It does not enroll existing accounts. |
| Authority created on 0.4.x | [Upgrade its contract](#upgrade-an-older-authority) before renewal. |
| Working authority with an approaching expiry | [Renew the delegation](#renew-the-delegation). The delegation identifies the signing keys the authority and control plane can use for a limited time. |
| A primary root key is lost or suspect | Follow the [root key succession procedure](#replace-root-keys). |

Starting the [authority containers](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docker-compose.authority.yml) alone leaves the control-plane client off. It also leaves [verification on member devices](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/architecture.md#privacy-and-trust) unchanged.

## Set up the authority once

1. Start the [installed stack](https://github.com/Concord-Voice/Self-Hosted/wiki/Running-the-Server). The wrapper needs the running application database to count accounts.
2. Confirm the host has Docker, OpenSSL, Python 3, `od` and `cmp`.
3. Check that the default subnet `172.30.53.0/29` is free. The authority uses `172.30.53.2`. If the subnet overlaps another Docker network, set `AUTHORITY_SUBNET` and `AUTHORITY_IP` together in the [installation configuration](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets).
4. Prepare an empty, root-owned export directory outside the installation. Use a path without symlinks. Choose root-owned parent directories. Keep the directory and its parents free of group or public write access.
5. From the installation root, run **one** command. Replace `DIR` with the export directory.

For a fresh installation with zero accounts, run

```sh
sudo ./infrastructure/deploy/concord-selfhost authority init --export-dir DIR
```

For an installation with existing accounts, run

```sh
sudo ./infrastructure/deploy/concord-selfhost authority upgrade --export-dir DIR
```

Enter the recovery passphrase twice when prompted. It must have at least 12 characters. Wait for the realm identifier and anchors digest. Record the SHA-384 digest off the host.

Move `recovery-a.p8` and `recovery-b.p8` to separate offline media. Keep the passphrase apart from both. Protect the authority directory, by default `/etc/concord-authority`. The primary keys there are essential for renewal.

If setup stops, preserve the failure message. Confirm which files and volumes belong to that attempt before you follow any cleanup instructions. Never remove a working realm to retry setup. [Setup and lifecycle checks](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/selfhost-authority.sh)

## Check a separately configured control plane

The standard Compose files do not connect the control plane to the authority. For an installation with a separate integration, verify the network path and these inputs **inside the control plane**.

| Setting | Required input |
| --- | --- |
| `ACCOUNT_AUTHORITY_URLS` | A comma-separated list of distinct HTTPS origins, with optional ports. |
| `ACCOUNT_AUTHORITY_ANCHORS_PATH` | Absolute path to the realm’s public anchors. |
| `ACCOUNT_AUTHORITY_TRUST_PATH` | Absolute path to its current trust file. |
| `ACCOUNT_AUTHORITY_CREDENTIALS_DIR` | Absolute path to the control plane’s protected directory containing `cak` and `cp-tls-key`. |

Empty values count as set. Incomplete configuration prevents startup. If the delegation still grants `enroll_existing`, renew it first.

The configured client sends stored requests. Check the control-plane logs for `account authority delegation adopted` and the expected serial. If you see `authority_trust_unreadable`, check the trust file path, permissions and contents. For `authority_trust_halted` or `authority_delegation_refused`, verify the realm and current delegation before proceeding.

[Client configuration](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/authorityclient/config.go) · [Startup and events](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/authorityclient/startup/startup.go)

## Renew the delegation

Run `./infrastructure/deploy/concord-selfhost health --json` from the installation root. The `authority_delegation` check reports expiration status. It cannot establish that a client uses the authority.

* `authority_delegation_expiring` warns when 21 days or less remain. The check still passes.
* An expired delegation or unreadable expiry record fails the check. Inspect the error before renewing.

With both primary keys available, run

```sh
sudo ./infrastructure/deploy/concord-selfhost authority renew
```

1. Confirm the authority stays up. Record the new serial and 180-day expiry.
2. Update any separate copies of trust and control-plane signing credentials.
3. For a connected control plane, wait for the adoption log with the **new** serial before ending the drain. This usually takes about two minutes.
4. Repeat the health check. Confirm the expiry warning has cleared.

Use `--rotate-tls` only to replace the authority’s own TLS key during renewal. Wait until every client has the new delegation before renewing again. The next renewal removes the previous TLS key.

If the service stops after the wrapper installs the new keys, keep the new files. Fix the reported startup problem and recreate the service. Restoring the old files can conflict with the serial already in the database.

[Health output](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-machine-output.md) · [Renewal instructions](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/concord-selfhost#L298-L307)

## Upgrade an older authority

The [normal backup](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery) excludes the authority database. Before any upgrade, preserve that database and matching authority files separately. Keep the offline recovery materials under separate custody. Rolling back the stack can leave the authority on a newer schema. Check its startup even if the rest of the stack runs.

For a 0.4.x authority, read the [contract upgrade procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/self-hosting/authority-contract-upgrade.md) before changing releases.

1. With the new release in place, run `sudo ./infrastructure/deploy/concord-selfhost authority upgrade-contract`.
2. Keep `ceremony/rev1/` intact. The conversion uses that archive on retry.
3. Check that `public/contract-rev` contains `2`. Record the new anchors digest off the host.
4. [Renew](#renew-the-delegation) and check health.

A revision 1 realm that already replaced its root keys cannot convert. Stop and review the new-realm procedure. For a file access error, correct the cause and repeat the conversion.

## Replace root keys

A succession replaces all four root keys. It requires both current offline recovery keys. Follow the [key succession runbook](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/self-hosting/authority-key-succession.md), including the dry run. Wait until the trust file contains the new generation’s first delegation before you install it. Verify every distributed copy before retiring the previous generation’s keys.

## Changes after v0.6.0

In [later server source](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docs/architecture.md#privacy-and-trust), the first startup after upgrade creates a permanent server identity. If any account already has an authority binding, this step requires the authority settings. Restore all four settings before restarting.

Accounts created while the authority client is on can enroll their keys after sign-in. The device must prove that it holds the private key. After enrollment, the server refuses ordinary key replacement. Check [account recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery) before considering a reset.

If renewal interrupts enrollment, allow about five minutes after connectivity returns. If `authority_head_rollback` or `authority_head_refused` appears, check for an older authority database restore and review the [enrollment checks](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docs/self-hosting/authority-key-succession.md#what-a-renewal-does-to-a-pending-key-enrollment).

The same source adds `POST /api/v1/authority/relay` for signed cancellations from a device that may have signed out. With the authority client off, the route returns HTTP 404. This revision cannot yet create a pending root key change. A response from the route alone cannot confirm a cancellation. [Server changes](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/CHANGELOG.md)
