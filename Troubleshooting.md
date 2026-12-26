Start with the first failed check. If the database has not started, rebuilding the media service rarely teaches you anything about it.

## Get a bounded snapshot

Run the wrapper from the installation root as the deployment user. These commands show container state, named checks and a short control-plane log sample.

```sh
./infrastructure/deploy/concord-selfhost status --json
./infrastructure/deploy/concord-selfhost health --json
./infrastructure/deploy/concord-selfhost logs --no-follow --tail=20 control-plane
```

Plain `logs` follows the stream. Use `--no-follow` for a completed sample and substitute a service such as `coturn` or `media-plane`. Inspect logs locally before sharing excerpts. Keep email addresses, tokens, file paths that identify people and private addresses out of public reports.

`status --json` includes stopped containers and reports each container's state, health and exit code. Plain `status` lists running containers. A blank health field means the service has no health check.

`health` checks the installation as a whole. Check the process exit status as well as the JSON body. The output schema is currently 1. A check may be absent if an earlier step failed. [Output format](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-machine-output.md)

## Read the failure

| Symptom or failed check | First place to look | What establishes recovery |
| --- | --- | --- |
| The migration job cannot sign in | For a new host, complete [database setup](https://github.com/Concord-Voice/Self-Hosted/wiki/Running-the-Server#first-start-on-a-disposable-test-host). If you lost the owner files for an existing database, recover the originals. | Migration succeeds. The control plane starts with the runtime role. |
| A second start reports “no retirement route” after a failed media start | Check for `exited` or `restarting` in `status --json`. Follow [incomplete start recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Running-the-Server#recover-from-an-incomplete-start). | Startup finishes the media checks and two clients can join a call. |
| Preflight returns 2 | Read each result. For `ports`, check that `ss` can list UDP sockets. For `docker`, verify the Docker server version as the deployment user. | Repeat the read-only preflight. Each check returns true. |
| `selfhost-storage: model resolution refused` | Confirm the original installation root, the root `.env`, storage mode and required values. Both WebSocket budget keys must be present and nonempty. Avoid printing the full Compose model. | The wrapper resolves the same project and can return status. |
| `storage_minio_inactive` fails | In BYO mode, inspect the selected project's MinIO state. A running bundled container conflicts with external storage. Confirm the intended mode before changing containers. | The BYO model selects the external bucket and reports bundled MinIO inactive. |
| `control_plane` fails | Inspect control-plane status and a short log sample. Check database and Redis status, the security-event log directory and storage connectivity. | The control plane answers its local health endpoint. |
| `port_posture` fails | Compare rendered and running bindings with the self-host port table. Check the Docker/Compose versions and the selected overlay. | Only the application ports publish as designed. Check from another network too. |
| `proxy_provenance` fails | Check whether the Compose network changed. The guarded `up` path measures the gateway and updates both application services. Keep the trust routes exact. | Both running services and the persisted routes match the measured gateway. |
| `coturn_tls` fails | Check coturn and [certificate delivery](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates). | The local check returns the expected certificate on TCP 5349. |
| `authority_delegation_expiring` appears | The optional account-key authority is within 21 days of expiration. Schedule [delegation renewal](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-Key-Authority#renew-the-delegation) while the primary keys remain available. | Renewal passes and the warning clears. An expired delegation fails health. |

For a refused configuration, review [Configuration and secrets](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets). If startup reports a failed phase, treat the phase as a starting point. It can identify build, dependency startup, media liveness or protocol readiness without identifying the cause.

## When local health passes

| What the user sees | Check outside the host |
| --- | --- |
| A send fails with HTTP 507 or `message_storage_capacity` | Check the [message ID limits](https://github.com/Concord-Voice/Self-Hosted/wiki/Message-Capacity) for the account and installation. Deleting messages will not release reserved IDs. |
| Requests return HTTP 429 | Pause retries and honor `Retry-After` when present. Check for other clients sharing a network. On newer builds, distinguish browser preflight requests from the [API request itself](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-and-API-Integration). |
| A phone code never arrives | Check [phone status and delivery](https://github.com/Concord-Voice/Self-Hosted/wiki/Phone-Verification) before requesting another send. A timeout can leave a delivery in progress. |
| A bug report disappears | Check the destination and integration settings. Use a report without private details to [test submission](https://github.com/Concord-Voice/Self-Hosted/wiki/Feedback-and-Screenshots). |
| Desktop cannot connect to the instance | Resolve the base and API names from the affected network. Check the hostname, certificate chain, dates and client trust. Verify the API's client-configuration and capability routes through nginx. |
| Registration succeeds but no verification email arrives | Check the configured sender against the mail provider's allowed senders. Check [SMTP credentials and STARTTLS](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets#mail-and-optional-feedback). Check provider delivery results for a test message. |
| A message arrives but the attachment will not open | Use two authorized test accounts. Upload a fresh small file, then retrieve and open it on the other device. Check storage credentials, bucket availability and whether the recipient has the conversation key. |
| Chat works but the call fails | Check `media.<domain>` for signaling, the advertised IPv4 and UDP 40000 to 41999 for direct media. For a relayed call, check TURN connectivity and UDP 49152 to 49252. Record [relay allocation and two-way audio](https://github.com/Concord-Voice/Self-Hosted/wiki/Voice-and-TURN-Checks) separately. |
| Problems return after network recreation | Recheck the gateway route and both trust settings. Run the wrapper's health check before retesting external traffic. |

For a support report, include the build, affected client, storage mode, named failure and shortest repeatable user action. A local certificate check and an authenticated remote call answer different questions. [Network plan](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server) · [Public-host checks](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-public-acceptance.md)

## When only Mobile fails

Check the [phone's sign-in message](https://github.com/Concord-Voice/Mobile/wiki/Connection-and-sign-in-errors) and record the platform and build. Use the [HTTPS API address](https://github.com/Concord-Voice/Mobile/wiki/Sign-in-and-saved-sessions) without `/api/v1`. On a phone, `localhost` points to the phone.

If sign-in succeeds but chat disconnects, check the WebSocket route `/api/v1/ws`. [Mobile](https://github.com/Concord-Voice/Mobile/blob/8f8a7e10c72c06963b0499a642a9f26bf7f0f1bb/src/core/socket.ts) sends the origin `app://concord-mobile`. The [v0.6.0 production configuration](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docker-compose.production.yml#L191-L195) includes that origin. Check a custom allowlist for the same value.

If only one attachment fails, check the [file prompt on the phone](https://github.com/Concord-Voice/Mobile/wiki/Messages-and-attachments) before changing storage settings.

## When only Desktop fails

Start with **Settings → About & Updates → Client Info → App Version** if you can sign in. Record the server release as well. For steps on the member’s computer, see [Desktop troubleshooting](https://github.com/Concord-Voice/Desktop/wiki/Troubleshooting). For a recent upgrade, repeat the [two-client check](https://github.com/Concord-Voice/Self-Hosted/wiki/First-Server-Rehearsal#verify-the-first-users).

| Symptom | Next check |
| --- | --- |
| **Checking server…** stays on screen | Look for the approval dialog. Confirm the address with the operator. [Connect to the right instance](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In#connect-to-the-right-instance). |
| The address “didn’t respond like a Concord server” | Check both [public endpoints](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features#read-what-this-instance-advertises). Expect JSON from the API host. A login page or redirect indicates a routing problem. |
| A security key works elsewhere | Check the selected hostname, relying party ID and [allowed origins](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In#check-a-security-key-or-device-prompt). |
| Key delivery returns `CLIENT_VERSION_TOO_OLD` | For v0.6.0, [update Desktop](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Updates) to 0.4.4 or later. Also check the configured version minimum. |
| A member cannot open older messages | Check whether the device still has the account key. Read the [recovery choices](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery) before resetting anything. |
| Uploads stop at 25 MiB or 128 MiB | Compare the [advertised limit and chunked upload support](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Messages-and-Uploads#find-the-attachment-limit). They have different causes. |
| GIFs or link previews disappear | For [GIFs](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Messages-and-Uploads#if-gifs-do-not-load), check the client version and provider configuration. For links, check the [member’s preview policy](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Invites-and-Link-Previews). |
| A member cannot speak or share sound | Check [microphone selection, mute and shared sound](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Voice-and-Screen-Sharing). Then check [channel permissions](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation). |

## Read an automated check

The JSON object goes to stdout. The operator's explanation goes to stderr. For monitoring, consume the fixed fields and the exit status. Keep human output out of your JSON parser. These abbreviated examples illustrate two different failures.

A failed prerequisite prevents setup. Preflight exits 2 if a check fails.

```json
{"schema":1,"checks":[{"name":"docker","ok":false}],"ok":false}
```

A running control plane can coexist with a failed relay certificate check. Health returns a nonzero exit status in this case.

```json
{"schema":1,"checks":[{"name":"control_plane","ok":true},{"name":"coturn_tls","ok":false}],"ok":false}
```

An unknown schema needs a reader update. Treat a truncated object, timeout or missing expected check as incomplete evidence. A valid `ok:true` still describes the checks that ran on this host. Keep a separate client-side check for external ingress.

If the sign-in page appears but the Admin Console says **Unable to verify session**, check the protected metrics reader. The basic configuration disables metrics by default. Its health response also participates in the console's initial session check. [Admin Console](https://github.com/Concord-Voice/Self-Hosted/wiki/Admin-Console)
