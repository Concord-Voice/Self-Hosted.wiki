If someone reports dropped calls, the Admin Console can tell you whether media traffic changed across the instance. If someone wants a moderator role, open their community in the app. The browser console and the app use separate accounts and permissions. [Community permissions and moderation](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation)

## Choose where to help a Desktop user

| Report | Where to start |
| --- | --- |
| One person cannot sign in | Check the [instance address and verification options](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In). Admin security keys use separate settings. |
| The problem affects one channel or role | Check [community permissions](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation) in Desktop, including the channel overrides. |
| One person cannot share sound | Check [the operating system, audio source and viewer controls](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Voice-and-Screen-Sharing). |
| Calls fail across communities | Compare the time of the reports with the media and host views below. Then check [external connectivity](https://github.com/Concord-Voice/Self-Hosted/wiki/Troubleshooting#when-local-health-passes). |

## Get into the console

Open `/admin/` on the HTTPS admin host that your operator configured. Complete the Cloudflare Access check. The console then asks for a separate administrator account and security key.

### Prepare the admin host

On Self-Hosted v0.6.0, the console is optional. The control plane mounts its routes only with `ADMIN_CONSOLE_ENABLED=true`. Before enabling it, check each item with the host operator.

| Check | Required configuration |
| --- | --- |
| Address | Use a dedicated HTTPS admin hostname. Route `/admin/` there. Keep the console off the public API and member sites. The supplied admin nginx template uses TLS 1.3. |
| Edge access | Configure the application audience in `CF_ACCESS_AUD` and the HTTPS team domain in `CF_ACCESS_TEAM_DOMAIN`. The proxy must forward the Access assertion. |
| Security keys | Use a separate `ADMIN_WEBAUTHN_RP_ID` for the admin host. Include the console’s full HTTPS origin in `ADMIN_WEBAUTHN_RP_ORIGINS`. The first entry supplies the enrollment address. |
| Approved devices | List the approved hardware key model identifiers in `ADMIN_WEBAUTHN_ALLOWED_AAGUIDS`. Include the models administrators will use for backup keys. |
| Portal health | Check the operations metrics reader and node configuration below. Without them, sign-in can succeed while the portal remains unavailable. |

If the browser receives HTTP 403 with `cross_origin_request`, reopen the console directly at its admin address. Compare the browser’s scheme, host and port with `ADMIN_WEBAUTHN_RP_ORIGINS`. Changing the member-facing `ALLOWED_ORIGINS` cannot fix this error.

[Production settings](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/pkg/config/config.go) · [Admin ingress](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/nginx/admin-console.conf.template) · [Browser origin check](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/middleware/admin_same_origin.go)

### Enroll the first administrator

The operator creates the account from a private host terminal. With the standard container name, replace `adminhandle` below with the new administrator’s username. Use 1 to 64 lowercase ASCII letters, digits, periods, underscores or hyphens. Start and end with a letter or digit. The server [rejects names that look like existing admin names](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/admin/username.go).

Enter the password at the prompt. Keep the terminal output private.

```sh
sudo docker exec -it concordvoice-control-plane ./main admin bootstrap --username adminhandle
```

Complete enrollment within one hour. The invitation format depends on the server build.

| Server | What to open |
| --- | --- |
| **v0.6.0** | Use the one-time link exactly as the command printed it. It contains the invitation credentials. Keep the link out of screenshots and support messages. |
| **Source after [#855](https://github.com/Concord-Voice/Self-Hosted/pull/855)** | Open the clean `/admin/enroll` address. Enter **Username** and **Enrollment token** in the form. The page rejects a query string with HTTP 400. |

1. On **Enroll administrator**, enter the account password and a **Credential name** for the primary key.
2. Select **Enroll security key**. Touch the approved key when the browser asks.
3. Wait for **Security key enrolled**. If you canceled the browser prompt and see **Try again**, use it on that page.
4. If the [Host Agent](https://github.com/Concord-Voice/Self-Hosted/wiki/Host-Actions#connect-the-host-agent) is active, have the host operator import the primary key now.
5. Select **Continue to Admin Portal**. On **Admin sign in**, use the administrator username, password and security key.
6. After sign-in, [enroll a backup key](#enroll-a-backup-key).

The server consumes the invitation when enrollment starts. If you lose the pending form or the invitation expires, ask the operator to [reset enrollment](#recover-an-administrator-account). Do not reuse the old URL with a newer form.

[Bootstrap command](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/admin/adminctl.go) · [Released enrollment page](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/client/admin/src/EnrollScreen.tsx) · [New enrollment page](https://github.com/Concord-Voice/Self-Hosted/blob/f6f160277d607c0949ac4d72d86e24e0e0791b7a/client/admin/src/EnrollScreen.tsx) · [Invitation handling](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/admin/handlers.go)

### When the page says “Unable to verify session”

The console checks `/admin/api/v1/health` after sign-in. A 401 returns you to sign-in. A 503 can indicate an unavailable metrics reader. Check the following before you reset a password.

1. If the key check returns “service unavailable,” check the Host Agent and [first key import](https://github.com/Concord-Voice/Self-Hosted/wiki/Host-Actions#connect-the-host-agent).
2. If the portal health check fails, check `OPS_METRICS_ENABLED`. It defaults to false. The reader requires both the console and metrics.
3. Confirm `OPS_METRICS_ROLE=local`. The assigned [node ID](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/opsmetrics/envelope.go#L46-L51) in `OPS_METRICS_NODE_ID` starts with `cvn_` followed by 16 characters from `a-z` and `2-7`.
4. Check that `OPS_METRICS_SHARED_SECRET` has at least 32 bytes. Keep the secret out of diagnostics.
5. After the operator restores the reader, select **Retry**. Confirm that **Host Overview** opens.

[Browser session check](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/client/admin/src/App.tsx) · [Metrics configuration](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/pkg/config/opsmetrics.go) · [Health reader](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/opsmetrics/handlers.go)

After sign-in, an **Admins added** notice reports newly added administrators. If the count surprises you, check the admin audit log. It concerns instance administrators, separate from the people joining your communities. [Sign-in notice](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/client/admin/src/AdminsAddedNotice.tsx)

## Choose a view

The **Operations** rail opens on **Host Overview**. Pick the question first.

| What you want to know | Where to look |
| --- | --- |
| Is the host running short on resources? | **Host Overview** shows host measurements. **Services** breaks out service health and resource readings. |
| How many people are active? | **Users & Activity** shows registered accounts, pending registrations, active users, connections and throughput. The active-user window changes the period behind the count. |
| Did traffic or errors change? | **Counters** shows control-plane and media measurements. Derived rates need consecutive samples. An unavailable rate after a restart does not mean zero traffic. |
| Did this start yesterday? | In **Time Series**, select a metric. Choose the 24-hour or seven-day window to see the trend. |
| Which service changed state in this tab? | **Health & Changes** shows current service health. **Observed since this tab opened** lists changes this tab saw. Reloading the page starts a new observation window. |
| Which container exited, and what did it log? | **Server** reads the host through the optional Host Agent. It has its own **Refresh** and **Show logs** controls. [Host actions](https://github.com/Concord-Voice/Self-Hosted/wiki/Host-Actions) |

These views show aggregate metrics. The basic Self-Hosted Compose model keeps the managed metrics collector inactive. A missing sample can mean the metric has no publisher. If you can open the console, **Server** can read container state from the Host Agent. Otherwise, check status on the host. **UTC** and **Local** change how the console displays timestamps. [Workspaces](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/client/admin/src/workspaces.tsx) · [Polling and navigation](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/client/admin/src/Portal.tsx)

## Adjust warning thresholds and text

1. Open **Settings** in the console toolbar.
2. Set the warning and critical thresholds for the readings you want to highlight. The warning value must be lower than the critical value.
3. Under **Interface font**, choose **Source Sans**, **Atkinson Hyperlegible** or **OpenDyslexic**.
4. Select **Save settings**.

These settings change the display in this browser. Other administrators keep their own thresholds. **Reset defaults** restores the form values. Select **Save settings** to keep them. [Preference validation and storage](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/client/admin/src/preferences.ts)

## Enroll a backup key

In **Security keys**, check **Name** and **Added** to see which keys belong to this admin account. Enter a **New key name** and choose **Add a backup key**. Touch an existing key first. Then touch a different physical key for the new credential. Store the backup somewhere you can reach if you lose the first.

If you use the Host Agent, take one more step. The host operator must export the authorizers again and import them on the host. The Host Agent can then trust the key for server actions. For the root-side steps, see the [host agent runbook](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-host-agent.md#agent-authorizer-administration). [Security keys screen](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/client/admin/src/SecurityKeys.tsx)

## Recover an administrator account

A session expires after 30 minutes without a session request or after eight hours in total. If your key still works, sign in again. A member’s [account recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery) cannot recover an administrator login.

### If repeated sign-in attempts fail

A [temporary lock](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/admin/lockout.go) can affect the account or the sign-in address. Stop retrying. Ask the host operator to check the admin audit log for `locked_out`. A lock lasts from one minute to one hour.

If the administrator still has the password and key, wait for the lock to expire. For urgent access, the operator must verify the administrator’s identity first. The operator can then [clear the account lock](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/admin/adminctl.go#L508-L546) from the host. Replace `adminhandle` with the verified username.

```sh
sudo docker exec concordvoice-control-plane ./main admin unlock -- adminhandle
```

The command leaves the password and keys intact. Any lock on the sign-in address must expire separately.

### If you lost a key or the invitation expired

**A full reset removes all the administrator’s keys, including the backup**. It invalidates old sessions and enrollment attempts. The password stays the same. Revoking a key in the Host Agent alone does not end an existing portal session.

For a lost key or expired invitation, have the host operator confirm the administrator’s identity first. Run the reset from an interactive terminal in the installation root. Replace `adminhandle` with the verified username.

```sh
sudo ./infrastructure/deploy/concord-selfhost admin reset-enrollment --username adminhandle
```

1. If the wrapper lists Host Agent authorizers, verify the account before you confirm. The wrapper revokes its host permissions before resetting enrollment.
2. If the reset fails after revocation, stop and check the reported failure. The host permissions may already be gone.
3. Use the new invitation to enroll the replacement key. Repeat the host import if required.
4. Verify a fresh sign-in. Enroll the backup key and repeat its import.

[Host reset procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-host-agent.md#resetting-an-administrator-with-host-agent-trust) · [Session limits](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/admin/session.go) · [Account reset](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/admin/repo.go) · [Session validation](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/admin/middleware.go)
