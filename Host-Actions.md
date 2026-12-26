The **Server** page in the Admin Console answers three different questions. Did the container start? Do the application's checks pass? What did the service log? Start there before you press **Restart**. Once a restart stops the control plane, you can lose the very page you used to request it.

## Connect the Host Agent

The Host Agent is optional. On Self-Hosted v0.6.0 it runs as root under systemd. The control plane contacts it through a local Unix socket. The [v0.6.0 download](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.6.0) includes the server archive. It does not include the `.deb` package described in the installation guide. To run the stack without the agent, use the [host commands](https://github.com/Concord-Voice/Self-Hosted/wiki/Running-the-Server).

1. Check the [installation instructions](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-host-agent.md#install) for your build. A server archive alone does not install the agent. A checkout installation requires a root-owned wrapper and trusted parent directories. The authorizer setup does not support rootless Docker or user namespace remapping.
2. Confirm that the `concord-agent` group exists on the host. Enable the [Admin Console](https://github.com/Concord-Voice/Self-Hosted/wiki/Admin-Console#prepare-the-admin-host) with its own settings.
3. From the installation root, run `./infrastructure/deploy/concord-selfhost up` during a maintenance window. The wrapper includes the [Host Agent overlay](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docker-compose.host-agent.yml) when both conditions hold.
4. On a new installation, enroll the administrator’s primary key. Before the first sign-in, follow the [first import procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-host-agent.md#first-import-on-a-new-overlay). The host operator must verify the exported key list and its exact SHA-256 before import.
5. Allow about 15 seconds for the first import. Sign in and enroll the backup key. Export and import the updated list. Repeat this step when you add keys.

**Upgrading an existing installation?** Use the [upgrade procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-host-agent.md#upgrading-an-existing-install) before changing the overlay. Prepare existing administrators’ key imports and confirm audit logging before the switch. An agent package upgrade alone leaves the installed server files in place.

### Check the connection without changing the server

Run these checks on the host. Expect an active service and a JSON health report. Inspect each reported check even when the socket answers.

```sh
systemctl is-active concord-agent
sudo curl --silent --show-error --unix-socket /run/concord-agent/agent.sock http://agent/v1/health
```

If the socket answers but **Server** reports an unreachable agent, check the overlay and the control-plane group membership. While the overlay is active, administrator sign-in also requires the agent to verify the imported key.

### If a fresh host opens the setup wizard

The [setup wizard](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-host-agent.md#setup-mode) runs only before the installation has a root environment file. Its HTTPS listener defaults to TCP 9443. Restrict access to your setup network. Use the private setup address from the host and compare the certificate fingerprint with the agent journal before continuing.

The setup window closes after one hour, when the agent stops or when the installer writes the environment file. Closing the browser does not cancel an installation. If the wizard closes after a failure, check the installer output before trying again. Remove any temporary firewall rule.

## Read the host

1. Sign in to the [Admin Console](https://github.com/Concord-Voice/Self-Hosted/wiki/Admin-Console) and choose **Server**.
2. Under **Containers**, check the service, status, state and image. A stopped service can show its exit code.
3. Read **Health checks** for the result of each application check. Container status and health load independently. Use **Refresh** to request both again.
4. Under **Logs**, choose a service and a line count, then select **Show logs**.

The service list includes `control-plane`, `media-plane`, `postgres`, `redis`, `nats`, `minio` and `coturn`. You can request 100, 200, 500 or 1,000 lines. The text box shows one snapshot. If you change the selection, click **Show logs** again and check the caption above the output. The console reads these records through a fixed set of Host Agent routes. [Server workspace](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/client/admin/src/ServerWorkspace.tsx) · [Service and line choices](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/client/admin/src/server.ts)

## Before you restart or update

If one person reports a problem, check the [Desktop symptoms](https://github.com/Concord-Voice/Self-Hosted/wiki/Troubleshooting#when-only-desktop-fails) first. A host restart interrupts other people’s calls. The **Update** action requests a server change. See the [v0.6.0 limits](#update-and-restore-limits-in-v060) below. Members [update Desktop](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Updates) on their own computers.

Before a planned change, record the server release and check [client compatibility](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features). After the job succeeds, [verify messages, files and calls](https://github.com/Concord-Voice/Self-Hosted/wiki/First-Server-Rehearsal#verify-the-first-users) with two test accounts.

## Choose a host action

**All six actions require a fresh security-key check**, including **Start** and **Back up now**. Verify the action and any selected release tag or archive in the console. The authenticator identifies the site. The approval applies to one request and expires after two minutes. If you change the selection or retry, start a new check.

Before enabling writes, the host operator must set up [independent alerts](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-host-agent.md#out-of-band-action-alert). Choose a destination that remains available during an outage. Run the documented alert test and confirm receipt. A missing alert configuration blocks writes. A delivery failure can occur after the agent accepts an action.

[Released console controls](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/client/admin/src/ServerActions.tsx) · [Action checks](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/admin/server_writes.go)

| Control under **Actions** | What the host does |
| --- | --- |
| **Start** | Runs the self-host startup path. If the control plane stops, you need host access to start it again. |
| **Stop** | Stops the stack. The browser can lose its connection before it receives the result. |
| **Restart** | Stops the stack and runs startup. Plan for a service interruption. |
| **Back up now** | Creates a backup in the installation's backups directory. Keep a separate copy of any external object bucket. |
| **Update to release tag** and **Update** | Requests a signed tag. The agent refuses downgrades. The v0.6.0 wrapper has no trusted release signer. |
| **Restore from backup** and **Restore** | Selects a backup by time and size. The v0.6.0 wrapper refuses a restore from a root-owned deployment directory. |

The host admits one write at a time. Backup and update share a limit of one admission per hour. A failed backup still uses that admission. On a TrueNAS-managed installation, the **Actions** section directs you to the appliance's controls. The console can still read status, health and logs. [Host action implementation](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/client/admin/src/ServerActions.tsx) · [Backups and recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery) · [Archive updates](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-archive-update.md)

## Update and restore limits in v0.6.0

**Update** requires a Git checkout and a signed tag. The [release signer list](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/release-signers) has no keys. The wrapper refuses every tag. For a basic archive installation, use the [archive procedure](https://github.com/Concord-Voice/Self-Hosted/wiki/Verify-and-Update-a-Release#rehearse-an-archive-update). Check the [separate agent upgrade instructions](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-host-agent.md#upgrading-an-existing-install) if you use the agent.

**Restore** can list a backup that the wrapper cannot restore. The [agent runs as root](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-host-agent.md#from-a-checkout). Its [ownership check](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/hostagent/runner.go#L51-L99) requires root to own the wrapper and its parent directories. The [restore command](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/selfhost-backup.sh#L22-L40) requires a named, non-root owner for `infrastructure/deploy`. On the standard agent installation, this check stops the job before it replaces data.

Keep the agent's ownership checks intact. [Rehearse recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery#test-the-recovery-point) on a separate host with the same release and installation type. A completed restore replaces data and ends existing sessions.

## Follow the result

After the key check, the agent returns a job ID. The console follows that job and shows its state and recent output. The jobs table shows the action, state and start time. Include those details when you report a failure. The console follows a running job every five seconds. It checks the jobs list every 30 seconds. A failed poll does not mean that the action failed.

**Do not restart the agent during a job**. That stops the job and clears the in-memory history of up to 16 jobs. If the console loses contact, check the latest job state before you submit another request.

| What happened | What to check next |
| --- | --- |
| The key prompt succeeded but the response disappeared | Reconnect and check the jobs list. The agent can finish a job after the browser disconnects. |
| The host reports another write in progress | Wait for its terminal state. An operator should also avoid running the wrapper by hand during that job. |
| A key works for sign-in but the agent rejects the proof | Ask the host operator to check the imported keys. Adding a key in the browser alone does not update that list. |
| Reads work but actions report missing alerts | The host operator must configure the agent's out-of-band alert destination. Browser display thresholds have a different purpose. |
| Restart reports `security_log_boundary_missing` | The agent refused before stopping the stack. Check the [security-event logging setup](https://github.com/Concord-Voice/Self-Hosted/wiki/Running-the-Server#first-start-on-a-disposable-test-host). |
| A restore reports `untrusted_backups` or `unknown_archive` | The agent requires a root-owned, private `backups/` directory. Select a regular archive file directly inside it. A backup in a deployment user’s private directory can be valid for the CLI but unavailable here. |
| The server replies `audit_unavailable` | The control plane could not record the action request. Restore audit logging before retrying. |
| Refresh or job polling reports too many requests | The Server routes share a 30-request limit per minute per client address. Close duplicate views and wait a minute. |
| The control plane stays down after a stop | Inspect the stack from the host console or an existing SSH connection. Follow the host runbook's break-glass procedure. |

The console records host reads and write requests in the admin audit log. If the outcome includes `may_have_started`, check the jobs list. On the host, compare the job ID with the agent audit record in `/var/log/concord-security/host-agent/events.jsonl`. Investigate any action that no administrator requested.

[Host job limits](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-host-agent.md#write-actions) · [Console audit and responses](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-host-agent.md#console-write-actions) · [Host recovery](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-host-agent.md#break-glass) · [Lost administrator key](https://github.com/Concord-Voice/Self-Hosted/wiki/Admin-Console#recover-an-administrator-account)
