Use these checks when text works but calls fail, or before you open a new instance to members. They cover Self-Hosted v0.6.0 and Desktop v0.6.3. Use two ordinary test accounts on separate networks. Record the server and client versions and the time of each test.

## Check the host first

Run these commands from the installation root as the deployment user.

```sh
./infrastructure/deploy/concord-selfhost status --json
./infrastructure/deploy/concord-selfhost health --json
```

Check the exit status and read each result. Look for the media plane and coturn in the container list. Expect `control_plane`, `port_posture`, `proxy_provenance` and `coturn_tls` to pass. A storage failure can stop the check early.

After an update, let `up` finish its media readiness checks before testing calls. If startup failed, read the [startup recovery instructions](https://github.com/Concord-Voice/Self-Hosted/wiki/Troubleshooting) first. The local TLS check verifies the certificate that coturn serves on the host. An external call uses additional network paths.

Before you test voice, [check the client configuration](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features#read-what-this-instance-advertises). Compare `mediaPlaneUrl` and `turn.host` with your public DNS names. The defaults are `https://media.example.com` and `turn.example.com` for the domain `example.com`.

## Check the external names

From a separate network, check the [DNS names and ports](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server#firewall). Replace `example.com` with your base domain. Use the normal trust store on the test machine.

```sh
domain=example.com
curl --fail --silent --show-error --write-out '\nHTTP %{http_code}\n' "https://api.$domain/nginx-health"
curl --fail --silent --show-error --write-out '\nHTTP %{http_code}\n' "https://api.$domain/health"
openssl s_client -connect "turn.$domain:5349" -servername "turn.$domain" \
  -verify 5 -verify_hostname "turn.$domain" -verify_return_error -tls1_3 -brief </dev/null
```

* The first request should return `ok` from nginx. The second reaches the control plane through nginx. Check for HTTP 200 on both. A redirect to a sign-in page does not count.
* The third command should complete a verified TLS 1.3 handshake for the TURN hostname. If it fails, check [certificate delivery and trust](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates).
* Test `media.<domain>` by joining a call. The nginx site serves Socket.IO at `/socket.io/` and rejects unrelated paths. Browsing to the root is an unreliable test.

## Test a call and identify its route

1. [Join the same voice channel](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Voice-and-Screen-Sharing) on both computers.
2. Speak from A to B, then from B to A. Record each result separately.
3. Check the selected network path on each client, where diagnostics are available.
4. Repeat on a controlled network that requires TURN for the client to reach the media server. Keep the TURN listeners reachable.
5. Test [screen video](https://github.com/Concord-Voice/Desktop/wiki/Calls-and-screen-sharing) and [shared sound](https://github.com/Concord-Voice/Desktop/wiki/Sharing-computer-audio) separately if your community uses them.

Desktop can choose a direct connection to the media server or use a TURN relay. It offers no relay-only switch for this test. If your Desktop diagnostics include `[ice] selected-pair`, compare the `send` and `recv-audio` entries for each client. The `type` describes that client's end of one transport.

| Observation | What you can record |
| --- | --- |
| `host`, `srflx` or `prflx` | The selected client path did not use a relay for that transport. |
| Successful TURN allocation | The relay assigned an address. A call can still choose a different path. |
| `relay` for `send` and `recv-audio`, with speech both ways | The tested client used TURN for outgoing and incoming speech. Check the other client separately. |
| Missing or unresolved diagnostic | Record the audible result. Leave the route unverified unless you have separate evidence. |

## Find the next check

| Symptom | Where to look |
| --- | --- |
| One member fails | Check [channel access](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Voice-and-Screen-Sharing) and [microphone settings](https://github.com/Concord-Voice/Desktop/wiki/Troubleshooting#nobody-can-hear-me). |
| Everyone can sign in but nobody can join | Check the media hostname, TLS, Socket.IO forwarding and media startup. Keep port 3000 on loopback. |
| Local calls work but external audio fails | Compare `PUBLIC_IP` with the reachable IPv4 address. Check UDP 40000 to 41999 at the router, host and provider. |
| Direct calls work but TURN allocation fails | Check `turn.<domain>`, UDP and TCP 3478, and TLS over TCP 5349. Use a fresh authenticated call. |
| Allocation works but relay audio fails | Check the relay address, NAT mapping and UDP 49152 to 49252. Check both call directions again. |

For a short log sample, run these commands and inspect the output locally.

```sh
./infrastructure/deploy/concord-selfhost logs --no-follow --tail=20 media-plane
./infrastructure/deploy/concord-selfhost logs --no-follow --tail=20 coturn
```

Share only the version, failure stage, transport type and observed result. Omit addresses, account details, credentials and raw logs.

## When a participant disconnects

After an unexpected loss, the server closes the media streams immediately. The roster can show **Disconnected** for up to 60 seconds. Rejoining the same channel during that interval can preserve temporary access. A moderator action, dismissal or a join elsewhere can end the grace period early. The shorter [Desktop countdown](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Voice-and-Screen-Sharing#keep-the-call-in-view-or-reconnect) is a separate timer.

If a poor connection coincides with a microphone pause or cooldown, record the notice and server version. After v0.6.0, [Self-Hosted #829](https://github.com/Concord-Voice/Self-Hosted/pull/829) excluded bandwidth probes from the audio packet limit. Check the installed build before you attribute a pause to that cause.

[Server voice lifecycle](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/architecture.md#joining-a-voice-channel) · [External verification](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-public-acceptance.md#manual-public-host-lane) · [TURN addresses](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/pkg/config/turn.go) · [Desktop transport diagnostics](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/services/voice/voiceService.ts)
