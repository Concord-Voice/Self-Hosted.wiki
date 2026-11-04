Use the `concord-selfhost` wrapper for day-to-day operation. Run it from the repository root.

```bash
./infrastructure/deploy/concord-selfhost <verb>
```

| Verb | What it does |
| --- | --- |
| `up` | Start the stack. Database migrations run on their own at startup. |
| `status` | Show what is running. |
| `health` | Check that the services answer. |
| `logs` | Show service logs. |
| `stop` | Stop the stack and keep the containers. |
| `down` | Remove the containers and network. Named volumes, which hold your data, stay. |

`activity-history-activate` and `activity-history-rollback` turn the Activity History feature on for the first time, or back out of it. `up` never does that on its own.

## First start, in order

The installer prints these steps when it finishes. Do them in this order:

1. Open the firewall. See [Planning your server](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server#firewall).
2. Run the certificate command it printed. See [TLS certificates](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates).
3. Install the rendered nginx site, test it with `sudo nginx -t`, and reload nginx.
4. Prepare the security-event log location, once per host: `sudo infrastructure/deploy/selfhost-security-event-logging.sh security-event-logging`. `up` refuses to start until it exists.
5. Run `concord-selfhost up`.
6. Run `concord-selfhost health`.

A green `health` proves the services answer on the host. It does not prove your firewall is right. Check from a machine outside your network too.
