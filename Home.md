Welcome to the Concord Voice Self-Hosted wiki! You run the server, choose where it stores files, and manage the hardware your community calls through.

## Release status

The [published v0.3.0 release](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.3.0) includes the bundle, manifest and checksums.

| Build checked on November 30, 2026 | Result |
| --- | --- |
| Official v0.4.0 draft at `6a7dd8f` | Environment and local certificate checks passed. nginx validation and coturn startup checks failed. The release review retained the publication hold. [Release review](https://github.com/Concord-Voice/Self-Hosted/pull/468) |
| Corrected local archive from `dc1ec2cb22` | The stack started on a fresh Ubuntu 24.04 ARM64 guest. Health, HTTPS, media signaling and TURN TLS checks passed. The guest had the expected media ports. [Startup fix and rehearsal](https://github.com/Concord-Voice/Self-Hosted/pull/471) |

Use the following guides for source rehearsals or an existing installation. Check the [acceptance record](https://github.com/Concord-Voice/Self-Hosted/issues/74) for official bundle verification and public-host results. Find published assets on the [Releases page](https://github.com/Concord-Voice/Self-Hosted/releases).

## Guides

* [How it works](https://github.com/Concord-Voice/Self-Hosted/wiki/How-It-Works) follows a message, an upload and a call through the server.
* [Planning your server](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server) covers host requirements, DNS and ports.
* [Configuration and secrets](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets) maps each installer answer to its consumer and explains where to get credentials.
* [Storage](https://github.com/Concord-Voice/Self-Hosted/wiki/Storage) covers bundled storage and your own S3-compatible bucket.
* [TLS certificates](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates) covers issuance, import and a local lab.
* [Running the server](https://github.com/Concord-Voice/Self-Hosted/wiki/Running-the-Server) explains startup, health checks and the operator commands.
* [Backups and recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery) explains what an archive contains and what you must recover separately.
* [Security basics](https://github.com/Concord-Voice/Self-Hosted/wiki/Security-Basics) covers access, logging and credential custody.

For the app itself, see the [Desktop wiki](https://github.com/Concord-Voice/Desktop/wiki) or [Mobile wiki](https://github.com/Concord-Voice/Mobile/wiki).
