Run the `concord-selfhost` wrapper from the installation root as the deployment user. The first-start steps below apply to [Self-Hosted v0.6.0](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.6.0).

```sh
./infrastructure/deploy/concord-selfhost status
```

| Verb | What it does |
| --- | --- |
| `up` | Start the stack. The migration job runs before the control plane starts. |
| `status` | List running containers. Use `status --json` to include stopped containers and exit codes. |
| `health` | Check that the services answer. |
| `logs` | Show service logs. |
| `stop` | Stop the stack and keep the containers. |
| `down` | Remove the containers and network. Named volumes, which hold your data, stay. |

Activity History needs a separate first activation. Both `activity-history-activate` and `activity-history-rollback` require a drained deployment. Ordinary startup leaves the setting in place. [Wrapper options and required flags](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/concord-selfhost#L234-L284)

## First start on a disposable test host

If the installer already wrote the environment file, start at step 1 below. A second run will refuse the existing installation. On a fresh host, [run the installer once](https://github.com/Concord-Voice/Self-Hosted/wiki/First-Server-Rehearsal#configure-the-instance). Keep its printed commands.

1. Allow the required application ports. See [Planning your server](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server#firewall).
2. Run the certificate command from the installer. See [TLS certificates](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates).
3. Copy `infrastructure/deploy/nginx/concordvoice.rendered.conf` into `/etc/nginx/conf.d/` as the host administrator.
4. Test the site with `sudo nginx -t`.
5. If the test passes, reload nginx.
6. Prepare the security-event log with `sudo infrastructure/deploy/selfhost-security-event-logging.sh security-event-logging`. Startup requires this host directory.
7. [Reserve UDP ports 40000 to 41999 and 49152 to 49252](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-quickstart.md#reserve-the-media-and-turn-ports) on Linux. Keep any existing reservations in the same list.
8. On a fresh install, run `sudo ./infrastructure/deploy/selfhost-db-roles.sh init-secrets` to prepare the database owner files.
9. As the deployment user, run `./infrastructure/deploy/concord-selfhost up`.
10. Run `./infrastructure/deploy/concord-selfhost health`.

The wrapper runs `control-plane-migrate` once with the database owner account before starting the control plane. The migration job should exit successfully. You will not see it among the long-running services. The control plane uses a separate account for normal requests.

Back up `/etc/concord-db/secrets` separately. If an existing database loses those files, recover the originals. A new password will fail against the existing database. [Database setup](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-quickstart.md#fresh-installation)

Use `status --json` for container state and `health --json` for named checks. Look for the storage model, published ports, proxy gateway and local coturn TLS checks. Check connection and relay behavior from outside your network. [Machine-readable output](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-machine-output.md)

After local health passes, [test from two devices](https://github.com/Concord-Voice/Self-Hosted/wiki/First-Server-Rehearsal#verify-the-first-users). Use separate accounts on the same instance. Confirm that the second person can read a new message and open its attachment. Check audio in both directions. If only one client fails, check [client compatibility](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features).

The optional [Host Agent](https://github.com/Concord-Voice/Self-Hosted/wiki/Host-Actions) exposes selected wrapper commands through the Admin Console. It requires separate administrator enrollment and authorization for host changes. Avoid running a manual command while the console runs a write job. [Agent setup](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-host-agent.md) · [Backups and recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery)

## Recover from an incomplete start

Use this procedure only when `up` stopped before the media plane finished starting. Look for `exited` or `restarting` in `status --json`. A second `up` or `stop` can report **media-plane lacks its exact retired association** or **media-plane has no retirement route**.

1. Record the first startup error. Coordinate downtime because the next step stops the entire stack.
2. From the same installation root, run `./infrastructure/deploy/concord-selfhost down`. This keeps the named volumes. Leave the voice checks in place.
3. Correct the original error. For a port conflict, verify both UDP reservations from step 7 above. Keep the host's other reservations.
4. Run `./infrastructure/deploy/concord-selfhost up`. Recheck status and health. Complete the [voice and TURN checks](https://github.com/Concord-Voice/Self-Hosted/wiki/Voice-and-TURN-Checks) from another network.

[Startup recovery in v0.6.0](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-quickstart.md#if-a-start-fails-partway)

## Stop for maintenance

1. Tell the community when new writes and voice calls should stop. Coordinate with anyone authorized to start a Host Agent job.
2. From the normal installation root, record `status --json` and `health --json`.
3. To stop the services while retaining their containers, run `./infrastructure/deploy/concord-selfhost stop`. Expect active calls to disconnect.
4. If the maintenance requires container removal, run `./infrastructure/deploy/concord-selfhost down` after `stop` succeeds. This removes the project network and keeps named volumes.
5. After maintenance, start from the same installation path with `./infrastructure/deploy/concord-selfhost up`.
6. Check status and health. Repeat the two-device test before reopening the instance.

If you initialized the [account-key authority](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-Key-Authority), check its result separately. The [wrapper](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/concord-selfhost#L568-L579) can report an authority warning after a successful stack operation.

A later `up` can create a new Docker bridge after `down`. The wrapper measures the gateway before starting the application. An unexpected empty instance deserves a project and volume check before new accounts or messages arrive.

## Read status during startup

Check the container's `state` and `health` together. A container can show `running` while its health still reads `starting`. A service without a Docker health check has a blank health field. The wrapper's separate health command checks live port bindings, proxy provenance and coturn TLS.

To follow one service, run `./infrastructure/deploy/concord-selfhost logs media-plane`. To capture a completed sample, add `--no-follow --tail=20` before the service name. Look for the first failed phase rather than treating later dependent-service failures as separate incidents. [Troubleshooting](https://github.com/Concord-Voice/Self-Hosted/wiki/Troubleshooting)

For a change that affects data, rehearse backup and recovery first. For an archive change, keep both verified releases and the original install path. [Backups and recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery) · [Verify and update a release](https://github.com/Concord-Voice/Self-Hosted/wiki/Verify-and-Update-a-Release)
