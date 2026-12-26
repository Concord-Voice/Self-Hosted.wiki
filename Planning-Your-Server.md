Check the UDP ranges below before you install [Self-Hosted v0.6.0](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.6.0). Can your provider and router forward them? A working HTTPS site alone tells you little about call quality or relay access.

## Host

* Start with a fresh Debian 12 or Ubuntu 24.04 machine. For an existing installation, use the [update guide](https://github.com/Concord-Voice/Self-Hosted/wiki/Verify-and-Update-a-Release).
* Install Docker Engine 29.8.2 or later and the Docker Compose plugin 2.33.1 or later. Give the deployment user access to Docker.
* Prepare nginx, Python 3, logrotate, OpenSSL and `ss` on the host. The [UDP check](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/install-selfhost.sh#L89-L98) requires `ss`. For the `letsencrypt` mode, install Certbot too.
* Allow at least two CPUs, about 2 GiB of memory and about 10 GiB of free storage. Leave extra space for builds, database growth, attachments and backups.

From the verified installation root, run this read-only check as the deployment user.

```sh
./infrastructure/deploy/install-selfhost.sh --preflight-only --json
```

Expect exit status zero and `"ok":true`. The [installer](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/install-selfhost.sh) checks the OS, Docker and Compose, resources, logrotate and occupied ports. It checks TCP 8080, 3000, 3478 and 5349 plus the UDP ports below. Check ports 80 and 443 separately for nginx. Verify DNS, certificates and external reachability after setup.

## Network

Use a lowercase base domain such as `example.com` in the installer. For a direct installation, point all four DNS A records at the host's reachable IPv4 address.

| Name | What uses it |
| --- | --- |
| `example.com` | Base domain and certificate |
| `api.example.com` | Sign-in, messages and WebSocket traffic |
| `media.example.com` | Call signaling over HTTPS and Socket.IO |
| `turn.example.com` | STUN and TURN, including the TLS listener |

Set `PUBLIC_IP` to the IPv4 address callers can reach. The media server and coturn both advertise it. A private address can work for a LAN rehearsal. Each test device must resolve the service names on that network. Internet callers need a routable address and the corresponding firewall and NAT rules. The basic installation does not support IPv6-only TURN.

## Firewall

Keep a separate management connection available. Check these application ports at the provider firewall, router and host.

| Port | Protocol | Purpose |
| --- | --- | --- |
| 80 | TCP | nginx redirects and ACME challenges |
| 443 | TCP | HTTPS, WebSocket and call signaling |
| 3478 | UDP and TCP | STUN and TURN requests |
| 5349 | TCP | TURN over TLS |
| 40000 to 41999 | UDP | Direct media between clients and the media server |
| 49152 to 49252 | UDP | TURN relay traffic |

Keep the API and media signaling ports on `127.0.0.1` only (`8080` and `3000`). PostgreSQL, Redis, NATS and bundled MinIO have no public host port. Check every address family that you publish.

On IPv4, Docker processes published ports before UFW. Use the installer's host firewall instructions and check Docker's port bindings and upstream rules separately.

### Reserve the UDP ranges

Before the first start, read `/proc/sys/net/ipv4/ip_local_reserved_ports`. Follow the [Linux reservation procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-quickstart.md#reserve-the-media-and-turn-ports). Include both ranges and all existing reservations in the same list. The setting replaces the previous list.

Check the result again. Reservation keeps the host from assigning those ports to outgoing connections. It does not free ports already in use or open the firewall.

## Decide before you start

* Choose [bundled storage or your own S3 bucket](https://github.com/Concord-Voice/Self-Hosted/wiki/Storage) before installation.
* Select a [certificate mode](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates) that your members' devices can trust. Plan for TLS 1.3 on HTTPS and TURN over TLS.
* Prepare SMTP and the other [installation settings](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets).

Give members the HTTPS API address, such as `https://api.example.com`. Leave off `/api/v1`. See [Desktop connections](https://github.com/Concord-Voice/Desktop/wiki/Connecting-to-a-Self-Hosted-Server) and [Mobile sign-in](https://github.com/Concord-Voice/Mobile/wiki/Sign-in-and-saved-sessions) for the two screens.

## Choose the proxy mode

Use `direct` when nginx sees clients directly. Behind a Cloudflare proxy, this mode attributes requests to the edge address. With a shared address, several clients can hit the same sign-in limit.

For individual client addresses, `cloudflare-aop` requires a custom Authenticated Origin Pull certificate for the API and base domain. Keep the media hostname DNS-only. Install the public CA bundle and follow the [staged proxy checks](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-quickstart.md#cloudflare-proxied-api-attribution). Keep CA and client private keys outside the installation. The wrapper discovers the internal Docker gateway independently of this choice.

[The nginx template after v0.6.0](https://github.com/Concord-Voice/Self-Hosted/pull/851) counts browser preflight requests separately. When nginx limits requests, it returns HTTP 429 with `Retry-After`. Check which site configuration nginx actually loaded before you interpret a rate-limit response.

## Verify your network from the outside

After the [first start](https://github.com/Concord-Voice/Self-Hosted/wiki/Running-the-Server#first-start-on-a-disposable-test-host), resolve all four names from a separate network. Verify each certificate and check that only the intended services answer. Then run the [voice and TURN checks](https://github.com/Concord-Voice/Self-Hosted/wiki/Voice-and-TURN-Checks). Record direct audio, TURN allocation and relayed audio separately.

[Network architecture](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/architecture.md#network-and-deployment) · [Published ports](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docker-compose.selfhost.yml) · [TURN ports](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docker-compose.yml)
