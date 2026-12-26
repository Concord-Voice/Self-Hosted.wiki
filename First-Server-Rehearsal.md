Start with a fresh machine and two disposable accounts. The useful result is a message the second account can read and a call both people can hear. A container marked `running` gets you part of the way there.

This procedure uses the [published v0.6.0 archive](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.6.0). For an existing installation, follow the [archive update procedure](https://github.com/Concord-Voice/Self-Hosted/wiki/Verify-and-Update-a-Release#rehearse-an-archive-update) instead.

The [fresh-host test](https://github.com/Concord-Voice/Self-Hosted/actions/runs/51309501297/job/158504717137) checked local TLS, port bindings, restarts and stored data on Ubuntu 24.04. You still need to check your own public network, mail and clients. [Server release guide](https://github.com/Concord-Voice/Self-Hosted/wiki/Server-Release-Guide)

## Prepare the host

1. Select Ubuntu 24.04 or Debian 12. Use a machine without an existing installation.
2. Give the deployment user access to the selected Docker daemon. Run the installer as this user.
3. Install the host tools. The v0.6.0 installer requires Docker Engine 29.8.2 or later and Compose v2.33.1 or later. Install Python 3, logrotate, nginx, OpenSSL and `ss`. If you choose `letsencrypt`, install Certbot.
4. Reserve the IPv4 address, DNS names and port ranges in [Planning your server](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server).
5. Gather the SMTP settings and your storage choice. Use [Configuration and secrets](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets) for each input.
6. [Verify the four release files](https://github.com/Concord-Voice/Self-Hosted/wiki/Verify-and-Update-a-Release#verify-a-candidate-before-extraction). On the host, compare the archive digest again after transfer.

## Extract the verified archive

Use the deployment account in a private directory. Start with the verified tarball and no existing `concord-selfhost-0.6.0` directory. See the [maintained installation guide](https://github.com/Concord-Voice/Self-Hosted/blob/1e4224f73123c30758c54541954b072147e7e019/docs/runbooks/selfhost-quickstart.md#fresh-installation) for v0.6.0. The quickstart inside the package still shows v0.4.0 filenames.

```sh
(
  umask 022
  tar --extract --gzip --same-permissions --no-same-owner --file concord-selfhost-0.6.0.tar.gz
)
```

After extraction succeeds, enter the installation directory and run the host check.

```sh
cd concord-selfhost-0.6.0 && ./infrastructure/deploy/install-selfhost.sh --preflight-only --json
```

Expect exit status zero and `"ok":true`. Check the [installer results](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/install-selfhost.sh) for OS, Docker, resources, log rotation and ports. If another process already uses a required UDP port, resolve that conflict and repeat the preflight.

## Configure the instance

1. From the installation root, run `./infrastructure/deploy/install-selfhost.sh`.
2. Choose the domain, certificate mode, client IP mode and TURN realm. Confirm the reachable IPv4 address.
3. Choose the storage backend and enter the mail settings.
4. Leave optional feedback and Activity History unconfigured unless you have a destination or disclosure ready.
5. Keep the printed commands. Continue with the firewall step in [Running the server](https://github.com/Concord-Voice/Self-Hosted/wiki/Running-the-Server#first-start-on-a-disposable-test-host).

The wizard writes a protected root `.env` and a rendered nginx site. It prints a separate certificate command for the host administrator. The site needs the certificate before nginx can load it. A second installer run refuses an existing environment.

For an unattended rehearsal, replace the interactive invocation with `./infrastructure/deploy/install-selfhost.sh --env-file /path/to/answers`. Give only the deployment account access to the answer file (mode `0600`). Use literal `CFG_` answer names from the [configuration guide](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets). The output `.env` uses different names.

## Verify the first users

Check [Desktop versions](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Updates) on both computers. Self-Hosted v0.6.0 requires Desktop 0.4.4 or later to send encryption keys. Give each tester the same HTTPS API origin, such as `https://api.example.org`. Both clients must trust the [certificate](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates#local-self-signed).

1. On the [Desktop connection screen](https://github.com/Concord-Voice/Desktop/wiki/Connecting-to-a-Self-Hosted-Server), choose **Connect to Self-Hosted Server**. Select **Continue**.
2. Enter the origin in **Server URL** and select **Connect to Server**. Review the requested origin in any approval dialog.
3. [Create a disposable account](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In) on that instance. Verify the email in an inbox you control.
4. On the second device, register or sign in to a different account. Bring both accounts into the same server and channel.
5. Send a short message and a [file within the server limit](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Messages-and-Uploads). Read both on the other device.
6. [Start a call](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Voice-and-Screen-Sharing) from separate networks. Check speech in both directions. Test screen video and shared sound separately.
7. Record whether the call used direct media or a relay. Verify each path separately before claiming both work.

Desktop reads the server's runtime configuration and capabilities before opening the account flow. A certificate error precedes password verification. A missing verification email points you toward SMTP. A working text exchange with silent audio points you toward the media address, firewall or relay. [Troubleshooting](https://github.com/Concord-Voice/Self-Hosted/wiki/Troubleshooting) · [Desktop connection code](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Auth/ServerInput.tsx)

### Check Mobile separately

If you also use a [Mobile build](https://github.com/Concord-Voice/Mobile/wiki/Building-from-Source), record its version. [Sign in](https://github.com/Concord-Voice/Mobile/wiki/Sign-in-and-saved-sessions) with one test account and the same API address. Open a direct message on the phone. Send a reply to the other account and check that it arrives. Record this result separately from the Desktop call.

## Verify public access separately

Use the [public-host checklist](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-public-acceptance.md#manual-public-host-lane) from a separate network you control. Check DNS, the HTTPS certificate chain and the served TURN certificate. Confirm the provider firewall and NAT allow the intended traffic. If you use ACME, test issuance and renewal on your domain. Local TLS tests do not establish trust on a second computer.

## Keep the rehearsal result

Record the source commit or archive digest, host OS, client versions and storage mode. Record local health, external HTTPS, mail, message delivery, attachment readback and calls separately. Keep account identifiers, inbox contents, certificates' private keys and environment values out of the report. [Acceptance checks](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-public-acceptance.md)
