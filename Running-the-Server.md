Use the `concord-selfhost` wrapper for day-to-day operation. Run it from the repository root.

```bash
./infrastructure/deploy/concord-selfhost <verb>
```

| Verb | What it does |
| --- | --- |
| `up` | Start the stack. Database migrations run on their own at startup. |
| `status` | List the containers and their state. |
| `health` | Check that the services answer. |
| `logs` | Show service logs. |
| `stop` | Stop the stack and keep the containers. |
| `down` | Remove the containers and network. Named volumes, which hold your data, stay. |

Use `activity-history-activate` for the first activation and `activity-history-rollback` for rollback. Both commands require a drained deployment. Ordinary startup leaves the setting in place.

## First start on a disposable test host

From the source checkout root, run `./infrastructure/deploy/install-selfhost.sh` as the deployment user. Use the wizard for secret entry. Complete each printed step in order. [Configuration and secrets](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets)

1. Open the firewall. See [Planning your server](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server#firewall).
2. Run the certificate command it printed. See [TLS certificates](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates).
3. Install the rendered nginx site at the location the wizard prints.
4. Test the site with `sudo nginx -t`.
5. If the test passes, reload nginx.
6. Prepare the security-event log with `sudo infrastructure/deploy/selfhost-security-event-logging.sh security-event-logging`. Startup requires this host directory.
7. Run `./infrastructure/deploy/concord-selfhost up`.
8. Run `./infrastructure/deploy/concord-selfhost health`.

Use `status --json` for container state and `health --json` for named checks. Look for the storage model, published ports, proxy gateway and local coturn TLS checks. Check connection and relay behavior from outside your network. [Machine-readable output](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-machine-output.md)

A corrected source archive passed these local startup checks on Ubuntu. The official v0.4.0 draft used an earlier archive. [Release status](https://github.com/Concord-Voice/Self-Hosted/wiki/Home#release-status)

The optional Host Agent exposes selected wrapper commands through the Admin Console. It requires separate administrator enrollment and authorization for host changes. Avoid running a manual command while the console runs a write job. [Host Agent](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-host-agent.md) · [Backups and recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery)

## Stop for maintenance

1. Tell the community when new writes and voice calls should stop. Coordinate with anyone authorized to start a Host Agent job.
2. From the normal installation root, record `status --json` and `health --json`.
3. To stop the services while retaining their containers, run `./infrastructure/deploy/concord-selfhost stop`. Expect active calls to disconnect.
4. To remove the containers and project network while retaining named volumes, use the wrapper's plain `down` verb.
5. Start from the same installation path with `./infrastructure/deploy/concord-selfhost up`.
6. Check the new status, local health and one authenticated client action before reopening the instance.

Choose the shutdown verb for the maintenance you need. A later `up` can create a new Docker bridge after `down`. The wrapper measures the gateway before starting the application. An unexpected empty instance deserves a project and volume check before new accounts or messages arrive.

## Read status during startup

Check the container's `state` and `health` together. A running container can still be starting. A service without a Docker health check has a blank health field. The wrapper's separate health command checks live port bindings, proxy provenance and coturn TLS.

To follow one service, run `./infrastructure/deploy/concord-selfhost logs media-plane`. To capture a completed sample, add `--no-follow --tail=20` before the service name. Look for the first failed phase rather than treating later dependent-service failures as separate incidents. [Troubleshooting](https://github.com/Concord-Voice/Self-Hosted/wiki/Troubleshooting)

For a change that affects data, rehearse backup and recovery first. For an archive change, keep both verified releases and the original install path. [Backups and recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery) · [Verify and update a release](https://github.com/Concord-Voice/Self-Hosted/wiki/Verify-and-Update-a-Release)
