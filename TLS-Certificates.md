The [Self-Hosted v0.6.0 installer](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/install-selfhost.sh) asks for a certificate mode. It prints a separate command for the host administrator. Run that command from the verified installation root before you install the nginx site.

| Mode | Use it when | Renewal |
| --- | --- | --- |
| `letsencrypt` | You control a public domain and can serve the ACME challenge. | Check the Certbot renewal schedule and deploy hook. |
| `import` | You have a certificate and matching private key. | Import a new pair before expiry. |
| `local` | You need a self-signed certificate for a trusted lab. | Run the helper again before expiry. |

## Let's Encrypt

Install Certbot on the host. Point the base domain and its `api`, `media` and `turn` names at the host. Make sure nginx can serve the challenge from `/var/www/html` on TCP 80 for each name. Replace the example domain and contact address.

```bash
sudo infrastructure/deploy/provision-cert.sh letsencrypt \
  --domain example.com --email ops@example.com
```

The helper installs a Certbot deploy hook for this domain's certificate directory. The hook ignores other certificates on the same host. If the helper reports a managed upload hook, stop and check which deployment owns it.

## Import

```bash
sudo infrastructure/deploy/provision-cert.sh import \
  --cert /path/fullchain.pem --key /path/privkey.pem --host example.com
```

Supply the full chain and the matching key. The helper checks the validity dates and the DNS names in the certificate's subject alternative names. Include `example.com`, `api.example.com`, `media.example.com` and `turn.example.com`. A wildcard such as `*.example.com` covers the three service names. Include the base name separately.

## Local (self-signed)

```bash
sudo infrastructure/deploy/provision-cert.sh local --host homelab.lan --ip 10.0.0.5
```

Use this mode only for a trusted lab. Desktop checks certificates through Chromium. **Trust This Server** approves the connection address. It cannot override an unknown issuer, an expired certificate or a hostname mismatch.

A local certificate can pass the server health check and still fail on every computer in the room. Desktop needs the operating system to trust the certificate or its issuer. Verify the certificate with the operator before you change client trust. Check [Mobile connectivity](https://github.com/Concord-Voice/Mobile/wiki/Connection-and-sign-in-errors) on the phone separately.

For a private CA, check trust on each client. Test the [Desktop connection](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In#connect-to-the-right-instance) before you invite members. [Desktop TLS modes](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/docs/self-hosted-client.md#tls-modes)

## Check delivery after issuance or import

The source pair lives under `/etc/letsencrypt/live/<domain>/`. The hook copies it to `/opt/concord/certs/coturn/`. Keep the source key root-only (`0600`) and the coturn key readable only by its runtime identity (`0400`).

1. Confirm that the helper reports `Certificate source and coturn delivery complete.`
2. Install the rendered nginx site. Run `sudo nginx -t` before you reload nginx.
3. Complete the remaining [first-start steps](https://github.com/Concord-Voice/Self-Hosted/wiki/Running-the-Server#first-start-on-a-disposable-test-host).
4. Run `./infrastructure/deploy/concord-selfhost health` as the deployment user.
5. Confirm that coturn serves the selected certificate. Then run the [external voice and TURN checks](https://github.com/Concord-Voice/Self-Hosted/wiki/Voice-and-TURN-Checks).

The local check connects to `127.0.0.1:5349`. It checks the configured base domain and compares the served certificate with the first certificate in coturn's copy. It trusts that copy directly. Check `turn.<domain>` separately from an external client that uses its normal trust store.

## Read the TLS report

The v0.6.0 nginx templates require TLS 1.3 for HTTPS on TCP 443. The coturn configuration requires TLS 1.3 for TURN over TLS on TCP 5349. A TLS 1.2-only client cannot use those listeners. Check the active configuration after an upgrade. Replacing the archive alone does not replace the nginx site.

A successful local check can print a line like this example.

```text
self-host coturn TLS ready (tls=TLSv1.3 key_exchange=unavailable pqc=unavailable)
```

| `pqc` | What this connection showed |
| --- | --- |
| `hybrid` | The check recognized a hybrid post-quantum key exchange. |
| `classical` | The check recognized a classical group. |
| `unknown` | The TLS library reported a group that the helper could not classify. |
| `unavailable` | The local runtime could not report the group. TLS 1.3 and the certificate check can still pass. |

The result describes one connection to coturn. Other clients and nginx can negotiate different groups. With `health --json`, the readable line goes to standard error. The JSON contains a `coturn_tls` check with an `ok` value.

## Recover a failed delivery or renewal

* **Missing or invalid source pair.** Correct the inputs and repeat the certificate command. Use Certbot for a Certbot-managed directory.
* **Valid source, failed delivery.** Use the copy command that the helper printed. Keep the existing certificate and application secrets. For `local` and `import`, preserve the protected previous generation until you verify recovery.
* **Missing or invalid Certbot hook.** Run the supplied `letsencrypt` command again with the original domain and email. Never install the generic copy script as a global renewal hook.
* **Handshake refused or leaf mismatch.** Check the hostname, dates, TLS version and coturn logs. Repeat local health and external verification after you correct the cause.

### An archive changes the coturn image

If you use Certbot and the coturn image changes, [prepare the renewal hook](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-archive-update.md#prepare-the-maintenance-window). Pause the actual renewal scheduler, wait for any renewal to finish and retain the existing executable hook. Stop if a lock or verification fails.

Wait for the new coturn container to start. Follow the [switch procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-archive-update.md#switch-the-install). The `provision-cert.sh renewal-hook` command replaces the hook and delivers the existing certificate. It uses the existing Certbot directory without contacting the certificate authority. Restore the previous scheduler state only after you verify the updated installation or recover the previous release.

[Certificate runbook](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/self-hosted-tls.md) · [TLS checks](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/selfhost-tls.py) · [Update and recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Verify-and-Update-a-Release)
