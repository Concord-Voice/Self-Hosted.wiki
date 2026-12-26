The **Server** page in the Admin Console answers three different questions. Did the container start? Do the application's checks pass? What did the service log? Start there before you press **Restart**. Once a restart stops the control plane, you can lose the very page you used to request it.

## Read the host

1. Sign in to the [Admin Console](https://github.com/Concord-Voice/Self-Hosted/wiki/Admin-Console) and choose **Server**.
2. Under **Containers**, check the service, status, state and image. A stopped service can show its exit code.
3. Read **Health checks** for the result of each application check. Container status and health load independently. Use **Refresh** to request both again.
4. Under **Logs**, choose a service and a line count, then select **Show logs**.

The service list includes `control-plane`, `media-plane`, `postgres`, `redis`, `nats`, `minio` and `coturn`. You can request 100, 200, 500 or 1,000 lines. The text box shows one snapshot. If you change the selection, click **Show logs** again and check the caption above the output. The console reads these records through a fixed set of Host Agent routes. [Server workspace](https://github.com/Concord-Voice/Self-Hosted/blob/main/client/admin/src/ServerWorkspace.tsx) · [Service and line choices](https://github.com/Concord-Voice/Self-Hosted/blob/main/client/admin/src/server.ts)

## Before you restart or update

If one person reports a problem, check the [Desktop symptoms](https://github.com/Concord-Voice/Self-Hosted/wiki/Troubleshooting#when-only-desktop-fails) first. A host restart interrupts other people’s calls. The **Update** action changes the server. Members [update Desktop](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Updates) on their own computers.

Before a planned change, record the server release and check [client compatibility](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features). After the job succeeds, [verify messages, files and calls](https://github.com/Concord-Voice/Self-Hosted/wiki/First-Server-Rehearsal#verify-the-first-users) with two test accounts.

## Choose a host action

The optional Host Agent runs these jobs as root. The host operator must configure an out-of-band alert destination and import your authorized public security key. The console asks for a fresh key touch for every write. Read the action and the selected tag or archive before touching your key. The authenticator prompt identifies the site.

| Control under **Actions** | What the host does |
| --- | --- |
| **Start** | Runs the self-host startup path. |
| **Stop** | Stops the stack. The browser can lose its connection before it receives the result. |
| **Restart** | Stops the stack and runs startup. Plan for a service interruption. |
| **Back up now** | Creates a backup in the installation's backups directory. Keep a separate copy of any external object bucket. |
| **Update to release tag** and **Update** | Requests the signed-tag update path. The agent checks the running version and refuses a downgrade. For an archive installation, consult the release pair's archive procedure. |
| **Restore from backup** and **Restore** | Selects a backup from the host's list by time and size. Restore replaces backed-up state and invalidates sessions. Read the recovery guide before choosing a backup. |

The host admits one write at a time. Backup and update share a limit of one admission per hour. A failed backup still uses that admission. On a TrueNAS-managed installation, the **Actions** section directs you to the appliance's controls. The console can still read status, health and logs. [Host action implementation](https://github.com/Concord-Voice/Self-Hosted/blob/main/client/admin/src/ServerActions.tsx) · [Backups and recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery) · [Archive updates](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-archive-update.md)

## Follow the result

After the key check, the agent returns a job ID. The console follows that job and shows its state and recent output. The jobs table shows the action, state and start time. Include those details when you report a failure. The Host Agent retains its latest 16 jobs in memory. Restarting the agent clears that history.

| What happened | What to check next |
| --- | --- |
| The key prompt succeeded but the response disappeared | Reconnect and check the jobs list. The agent can finish a job after the browser disconnects. |
| A second action reports that another write is running | Wait for its terminal state. An operator should also avoid running the wrapper by hand during that job. |
| A key works for sign-in but the agent rejects the proof | Ask the host operator to check the imported keys. Adding a key in the browser alone does not update that list. |
| Reads work but actions say alerts are missing | The host operator must configure the agent's out-of-band alert destination. Browser display thresholds have a different purpose. |
| The control plane stays down after a stop | Inspect the stack from the host console or an existing SSH connection. Follow the host runbook's break-glass procedure. |

The agent records host reads and write attempts. Host actions and their exact arguments require separate authorization from the admin session. For restore admission, lost keys and root-side recovery, use the [host agent runbook](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-host-agent.md).
