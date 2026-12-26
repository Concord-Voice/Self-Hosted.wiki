These examples use the certificate helper in the current source tree. Every Concord Voice server needs a certificate. The installer asks which mode you want, and `infrastructure/deploy/provision-cert.sh` does the work.

| Mode | Use when | Renewal |
| --- | --- | --- |
| **letsencrypt** (recommended) | You have a public domain and the host is reachable from the internet | Automatic |
| **import** | You already have a certificate, for example from a company CA | You re-import before it expires |
| **local** | A trusted home lab or LAN with no public domain | You re-run it before it expires |

## Let's Encrypt

```bash
sudo infrastructure/deploy/provision-cert.sh letsencrypt \
  --domain example.com --email ops@example.com
```

Point DNS for the base domain and its `api`, `media` and `turn` names at the host. Open TCP 80 and 443. Substitute your own domain and contact address.

## Import

```bash
sudo infrastructure/deploy/provision-cert.sh import \
  --cert /path/cert.pem --key /path/key.pem --host example.com
```

The certificate must cover the base name and the `api.`, `media.`, and `turn.` names. A base name plus a `*.example.com` wildcard covers all four. The tool checks the pair and its dates before it installs anything.

## Local (self-signed)

```bash
sudo infrastructure/deploy/provision-cert.sh local --host homelab.lan --ip 10.0.0.5
```

A self-signed certificate gives no protection against someone in the middle of an untrusted network. Use it only on a network you trust.
Desktop uses Chromium certificate validation. **Trust This Server** approves a connection to the displayed address. It cannot make an expired certificate, an unknown issuer or a hostname mismatch valid. For a private CA, confirm that the member’s operating system trusts it. Check client trust separately from the local coturn TLS check. [Desktop connection steps](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In#connect-to-the-right-instance) · [Desktop TLS modes](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/docs/self-hosted-client.md#tls-modes)

The full reference is [docs/runbooks/self-hosted-tls.md](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/self-hosted-tls.md).

## Check delivery after issuance or import

The source pair lives at `/etc/letsencrypt/live/<domain>/fullchain.pem` and `privkey.pem`. The copy hook delivers a separate pair to the directory that coturn mounts. The source private key is root-only. The delivered key has mode `0400` for coturn's runtime identity. Preserve those permissions.

1. Run the certificate helper command that the wizard printed for your domain.
2. Check its result before installing the generated nginx site. Correct a missing, mismatched or expired pair at its source.
3. Test the rendered site with `sudo nginx -t`. Reload nginx after the test passes.
4. Start the stack with the wrapper. Run `./infrastructure/deploy/concord-selfhost health --json`.
5. Look for a successful `coturn_tls` check. It opens a local TLS connection on TCP 5349 and compares the served leaf to the selected certificate.
6. Connect from a normal client on a separate network. Check the hostname, chain and trust on that client.

## Recover a failed delivery or renewal

If the source pair is valid but relay delivery fails, use the retry command printed by the helper. It retries the copy from the selected lineage. Preserve the existing source pair and application environment. Rerunning the fresh installer cannot repair a failed copy.

If a Let's Encrypt renewal hook is missing or invalid, rerun the shipped Let's Encrypt provisioner with the original domain and email. It restores the binding to that lineage. On an active server, verify both the renewed certificate at nginx and the leaf that coturn serves. A running renewal timer proves only that a timer exists.

For imported or local certificates, schedule manual replacement before expiry. The helper validates the candidate pair before switching generations. On a delivery failure, it attempts to restore and verify the prior source. Preserve the private retained generations until recovery completes. [TLS recovery details](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/self-hosted-tls.md#completion-and-recovery)
