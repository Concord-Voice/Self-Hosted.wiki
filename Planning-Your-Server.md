Plan these items before you install. The operator guide for each verified release has the final word. These are the needs of the current source tree.

## Host

* Debian 12 or Ubuntu 24.04. The current installer checks these exact releases.
* Docker Engine 29.8.2 or newer, and Docker Compose v2.33.1 or newer. The wrapper uses Compose gateway priority to identify the proxy.
* Host nginx, Python 3 and logrotate. The installer also checks CPU, available storage and memory. Its basic thresholds are two CPUs, about 2 GiB of RAM and about 10 GiB of free storage. Leave room for builds, database growth, attachments and backups.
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

Before the first start, reserve UDP 40000–41999 and 49152–49252 for media and TURN on Linux. Preserve any other reservations. This prevents outgoing connections from taking a port the server needs. [Port reservation procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-quickstart.md#reserve-the-media-and-turn-ports)

## Decide before you start

* **Storage:** bundled, or your own S3 bucket. You cannot switch later. See [Storage](https://github.com/Concord-Voice/Self-Hosted/wiki/Storage).
* **Certificates:** Let's Encrypt, import, or self-signed. See [TLS certificates](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates).

## Verify your network from the outside

1. Resolve the base domain and the API, media and TURN names from a network outside the host. Each answer must reach the planned service.
2. Check inbound rules at every boundary you control. This can include the provider firewall, home router, host firewall and Docker's published ports.
3. For nginx, verify HTTPS on the API hostname with normal certificate checking enabled. For Let's Encrypt HTTP validation, the base and service names need TCP 80.
4. Test call signaling on the media hostname. Then [place a Desktop call](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Voice-and-Screen-Sharing) between two separate networks.
5. Test the TURN relay path with controlled clients that require a relay. Record allocation and working two-way media separately.
6. Confirm the internal services have no public listener. Check the address families your host and DNS publish.

For a private lab, use an IPv4 address your test clients can reach. For an internet-facing test, a successful call inside the LAN cannot validate provider NAT or the public firewall. Record which network each client used.

## Choose the proxy mode

Use the default `direct` mode when host nginx sees clients directly. Behind a Cloudflare proxy, direct mode attributes requests to the edge address. For distinct client attribution, the source supports a custom Cloudflare Authenticated Origin Pull setup for the API and apex. Keep the media hostname DNS-only in that setup.

Set the proxy mode during configuration. Supply the custom public CA bundle and complete the staged trust and external checks before enabling it. Leave the CA and client private keys with their owners. The wrapper measures its internal Docker gateway on `up`. That gateway is independent of your public proxy choice. [Proxy configuration](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets#domain-network-and-certificates)
