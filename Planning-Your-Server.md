Plan these items before you install. The operator guide for each verified release has the final word. These are the needs of the current source tree.

## Host

* Debian 12 or Ubuntu 24.04. The current installer checks these exact releases.
* Docker Engine 29.8.2 or newer, and Docker Compose v2.33.1 or newer. The wrapper uses Compose gateway priority to identify the proxy.
* Host nginx, Python 3 and logrotate. The installer also checks CPU, available storage and memory.
* A fresh machine. The installer supports fresh installations only, and it refuses to overwrite an existing setup.

## Network

* An IPv4 address that callers can reach. Use a public IPv4 address for internet access. The basic coturn setup needs IPv4.
* A domain name, with DNS A records that point at the host for the base name and the `api.`, `media.`, and `turn.` names.

## Firewall

These are the application ports in the current Compose configuration. Plan separate, restricted management access for the host.

| Port | Protocol | Purpose |
| --- | --- | --- |
| 80, 443 | TCP | Web traffic and Let's Encrypt checks (nginx) |
| 3478, 5349 | TCP | TURN relay |
| 3478 | UDP | TURN relay |
| 49152 to 49252 | UDP | TURN relay range |
| 40000 to 41999 | UDP | Voice and video media |

PostgreSQL, Redis, and NATS do not listen on the host at all. The control plane (8080) and media plane (3000) listen on `127.0.0.1` only, behind nginx.

On IPv4, Docker publishes its ports ahead of UFW, so UFW alone does not block them. Allow the ports above in UFW anyway so IPv6 and UFW's own view stay correct.

Run the installer’s read-only checks on the candidate host before configuring it. A successful local check covers neither provider firewall rules nor router forwarding. [Installer source](https://github.com/Concord-Voice/Self-Hosted/blob/main/infrastructure/deploy/install-selfhost.sh)

## Decide before you start

* **Storage:** bundled, or your own S3 bucket. You cannot switch later. See [Storage](https://github.com/Concord-Voice/Self-Hosted/wiki/Storage).
* **Certificates:** Let's Encrypt, import, or self-signed. See [TLS certificates](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates).
