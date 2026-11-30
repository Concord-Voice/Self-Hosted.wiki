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
