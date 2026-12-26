Start with a fresh machine and two disposable accounts. The useful result is a message the second account can read and a call both people can hear. A container marked `running` gets you part of the way there.

Use the [host preparation](#prepare-the-host), [instance configuration](#configure-the-instance) and [two-client check](#verify-the-first-users) in that order. These steps exercise the current source on a disposable host. Check the exact release and the [published builds](https://github.com/Concord-Voice/Self-Hosted/wiki/Home#release-status) before using a bundle for a community.

## Prepare the host

1. Select Debian 12 or Ubuntu 24.04. Use a fresh checkout or an independently verified archive.
2. Give the deployment user access to the selected Docker daemon. Run the installer as this user.
3. Install the host tools. The current source checks Docker Engine 29.8.2 or newer and Compose v2.33.1 or newer. It also needs Python 3 and logrotate. Plan host nginx and the tools for your certificate mode.
4. Reserve the IPv4 address, DNS names and port ranges in [Planning your server](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server).
5. Gather the SMTP settings and your storage choice. Use [Configuration and secrets](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets) for each input.
6. From the checkout root, run the host check.

```sh
./infrastructure/deploy/install-selfhost.sh --preflight-only --json
```

Expect exit status zero and `"ok":true`. The preflight reports all five checks in one run. Fix a failed prerequisite on its own terms. For example, a process already using a media port can block setup even if nginx starts.

## Configure the instance

1. From the checkout root, run `./infrastructure/deploy/install-selfhost.sh`.
2. Enter the base domain, IPv4 address and certificate mode.
3. Choose the storage backend and enter the mail settings.
4. Leave optional feedback and Activity History unconfigured unless you have a destination or disclosure ready.
5. Complete the printed database setup before the first `up`. Follow the host steps in [Running the server](https://github.com/Concord-Voice/Self-Hosted/wiki/Running-the-Server#first-start-on-a-disposable-test-host).

The wizard writes a protected root `.env` and a rendered nginx site. It prints a separate certificate command for the host administrator. The site needs the certificate before nginx can load it. A second installer run refuses an existing environment.

For an unattended rehearsal, replace the interactive invocation with `./infrastructure/deploy/install-selfhost.sh --env-file /path/to/answers`. Prepare the file privately before using the installer. Use literal `CFG_` answer names from the [configuration guide](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets). The output `.env` uses different names.

## Verify the first users

Check [Desktop versions](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Updates) on both computers. Self-Hosted v0.6.0 requires Desktop 0.4.4 or later to send encryption keys. Give each tester the same HTTPS API origin with a certificate their client trusts.

1. On Desktop, choose **Connect to Self-Hosted Server**. Select **Continue**.
2. Enter the origin in **Server URL** and select **Connect to Server**. Review the requested origin in any approval dialog.
3. [Create a disposable account](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In) on that instance. Verify the email in an inbox you control.
4. On the second device, register or sign in to a different account. Bring both accounts into the same server and channel.
5. Send a short message and a [file within the server limit](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Messages-and-Uploads). Read both on the other device.
6. [Start a call](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Voice-and-Screen-Sharing) from separate networks. Check speech in both directions. Test screen video and shared sound separately.
7. Record whether the call used direct media or a relay. Verify each path separately before claiming both work.

Desktop reads the server's runtime configuration and capabilities before opening the account flow. A certificate error precedes password verification. A missing verification email points you toward SMTP. A working text exchange with silent audio points you toward the media address, firewall or relay. [Troubleshooting](https://github.com/Concord-Voice/Self-Hosted/wiki/Troubleshooting) · [Desktop connection screen](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Auth/ServerInput.tsx)

## Keep the rehearsal result

Record the source commit or archive digest, host OS, client versions and storage mode. Record local health, external HTTPS, mail, message delivery, attachment readback and calls separately. Keep account identifiers, inbox contents, certificates' private keys and environment values out of the report. [Acceptance checks](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-public-acceptance.md)
