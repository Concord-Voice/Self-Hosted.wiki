If someone reports dropped calls, the Admin Console can tell you whether media traffic changed across the instance. If someone wants a moderator role, open their community in the app. The browser console and the app use separate accounts and permissions. [Community permissions and moderation](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation)

## Choose where to help a Desktop user

| Report | Where to start |
| --- | --- |
| One person cannot sign in | Check the [instance address and verification options](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In). Admin security keys use separate settings. |
| One channel or role is affected | Check [community permissions](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation) in Desktop, including the channel overrides. |
| One person cannot share sound | Check [the operating system, audio source and viewer controls](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Voice-and-Screen-Sharing). |
| Calls fail across communities | Compare the time of the reports with the media and host views below. Then check [external connectivity](https://github.com/Concord-Voice/Self-Hosted/wiki/Troubleshooting#when-local-health-passes). |

## Get into the console

Open `/admin/` at the HTTPS admin address configured by your host operator. That address matters. The production control plane checks a Cloudflare Access assertion and the admin security key checks the WebAuthn origin. The basic configuration leaves `ADMIN_CONSOLE_ENABLED` off. Its public API hostname does not serve as an alternate admin address. [Admin route registration](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/api/admin_wiring.go) · [Production configuration](https://github.com/Concord-Voice/Self-Hosted/blob/main/docker-compose.production.yml)

The host operator creates the first admin out of band with the control plane's `admin bootstrap` command. Its one-time invitation expires after one hour. Treat the invitation as a credential. [Bootstrap implementation](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/admin/adminctl.go)

1. Open the one-time enrollment link from the operator who created your admin account.
2. Complete **Enroll administrator** with your password and a name for your physical security key.
3. Touch the approved key when the browser asks.
4. With the Host Agent authorizer overlay, ask the host operator to import your key before sign-in.
5. Open **Admin sign in**. Enter your administrator username and password, then complete the security key prompt.

Passing the edge sign-in gets your browser to Concord. You still need your local administrator credentials. If enrollment worked but the first login reports service unavailable, ask whether the first key import completed. The [first-import runbook](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-host-agent.md#first-import-on-a-new-overlay) gives the operator the exact order.

### When the page says “Unable to verify session”

The console checks its session by requesting `/admin/api/v1/health`. This route needs a configured metrics reader and node ID. Without a reader, it returns HTTP 503. The basic Self-Hosted configuration leaves metrics off, so enabling the admin routes alone does not make the workspaces available. Ask the host operator to check the reader and health response before resetting a password. Select **Retry** once the service recovers. [Browser session check](https://github.com/Concord-Voice/Self-Hosted/blob/main/client/admin/src/App.tsx) · [Health reader](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/opsmetrics/handlers.go)

After sign-in, an **Admins added** notice reports newly added administrators. Check the admin audit log if the count is unexpected. It concerns instance administrators, separate from the people joining your communities. [Sign-in notice](https://github.com/Concord-Voice/Self-Hosted/blob/main/client/admin/src/AdminsAddedNotice.tsx)

## Choose a view

The **Operations** rail opens on **Host Overview**. Pick the question first.

| What you want to know | Where to look |
| --- | --- |
| Is the host running short on resources? | **Host Overview** shows host measurements. **Services** breaks out service health and resource readings. |
| How many people are active? | **Users & Activity** shows registered accounts, pending registrations, active users, connections and throughput. The active-user window changes the period behind the count. |
| Did traffic or errors change? | **Counters** shows control-plane and media measurements. Derived rates need consecutive samples. An unavailable rate after a restart does not mean zero traffic. |
| Did this start yesterday? | In **Time Series**, select a metric. Choose the 24-hour or seven-day window to see the trend. |
| Which service changed state while I was watching? | **Health & Changes** shows current service health. **Observed since this tab opened** lists changes this tab saw. Reloading the page starts a new observation window. |
| Which container exited, and what did it log? | **Server** reads the host through the optional Host Agent. It has its own **Refresh** and **Show logs** controls. [Host actions](https://github.com/Concord-Voice/Self-Hosted/wiki/Host-Actions) |

These views show aggregate metrics. The basic Self-Hosted Compose model keeps the managed metrics collector inactive. A missing sample can mean the metric has no publisher. If you can open the console, **Server** can read container state from the Host Agent. Otherwise, check status on the host. **UTC** and **Local** change how the console displays timestamps. [Workspaces](https://github.com/Concord-Voice/Self-Hosted/blob/main/client/admin/src/workspaces.tsx) · [Polling and navigation](https://github.com/Concord-Voice/Self-Hosted/blob/main/client/admin/src/Portal.tsx)

## Adjust warning thresholds and text

1. Open **Settings** in the console toolbar.
2. Set the warning and critical thresholds for the readings you want to highlight. The warning value must be lower than the critical value.
3. Under **Interface font**, choose **Source Sans**, **Atkinson Hyperlegible** or **OpenDyslexic**.
4. Select **Save settings**.

These settings change the display in this browser. Other administrators keep their own thresholds. **Reset defaults** restores the form values. Select **Save settings** to keep them. [Preference validation and storage](https://github.com/Concord-Voice/Self-Hosted/blob/main/client/admin/src/preferences.ts)

## Enroll a backup key

In **Security keys**, check **Name** and **Added** to see which keys belong to this admin account. Enter a **New key name** and choose **Add a backup key**. Touch an existing key first. Then touch a different physical key for the new credential. Store the backup somewhere you can reach if you lose the first.

Host authorization has one more step. The host operator must export the authorizers again and import them on the host. The Host Agent can then trust the key for server actions. For the root-side steps, see the [host agent runbook](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-host-agent.md#agent-authorizer-administration). [Security keys screen](https://github.com/Concord-Voice/Self-Hosted/blob/main/client/admin/src/SecurityKeys.tsx)
