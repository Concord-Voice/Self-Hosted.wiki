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
Desktop uses Chromium certificate validation. It has no per-server trust prompt or custom CA importer. Check client trust separately from the local coturn TLS check.

The full reference is [docs/runbooks/self-hosted-tls.md](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/self-hosted-tls.md).
