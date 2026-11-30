Welcome to the Concord Voice Self-Hosted wiki! You run the server, choose where it stores files, and manage the hardware your community calls through.

## Release status

As of November 30 at 1:10 p.m. Eastern, [v0.3.0](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.3.0) was the latest public release. Its assets include the bundle, manifest and checksums.

| Build and check on November 30, 2026 | Result |
| --- | --- |
| Official v0.4.0 draft at `6a7dd8f`, local Ubuntu rehearsal | Environment and local certificate checks passed. nginx validation and coturn startup checks failed. The release review retained the publication hold. [Release review](https://github.com/Concord-Voice/Self-Hosted/pull/468) |
| Same official archive, protected-main acceptance on Ubuntu | The November 30 run passed the host and tool checks. Its rendered port check failed. The evidence covers the guest only. [Acceptance attempt](https://github.com/Concord-Voice/Self-Hosted/actions/runs/46471959338/attempts/1) · [Official release build](https://github.com/Concord-Voice/Self-Hosted/actions/runs/46313946757/attempts/1) |
| Corrected local archive from `dc1ec2cb22` | The stack started on a fresh Ubuntu 24.04 ARM64 guest. Health, HTTPS, media signaling and TURN TLS checks passed. The guest had the expected media ports. [Startup fix and rehearsal](https://github.com/Concord-Voice/Self-Hosted/pull/471) |
| v0.4.1-beta.1 candidate at `5a13ba1` | The official build passed. The protected Ubuntu run verified the bundle and passed the host, Docker and invalid-answer checks. The installer then returned `render / port_posture / COMMAND_FAILED` with valid answers. The cause is under investigation. Publication remains on hold. [Beta build](https://github.com/Concord-Voice/Self-Hosted/actions/runs/46478904623) · [Fresh-host acceptance](https://github.com/Concord-Voice/Self-Hosted/actions/runs/46479359118) |

Use the following guides for source rehearsals or an existing installation. Check the [acceptance record](https://github.com/Concord-Voice/Self-Hosted/issues/74) for official bundle verification and public-host results. Find published assets on the [Releases page](https://github.com/Concord-Voice/Self-Hosted/releases).

## Run your first server

1. [Plan the host and network](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server). Choose the DNS names, IPv4 address and ingress rules.
2. [Prepare the configuration and secrets](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets). Pick a [storage mode](https://github.com/Concord-Voice/Self-Hosted/wiki/Storage) and [certificate mode](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates).
3. [Rehearse the first install](https://github.com/Concord-Voice/Self-Hosted/wiki/First-Server-Rehearsal). Check the host, connect two test clients and verify mail, messages and calls.

## Help your community

* [How it works](https://github.com/Concord-Voice/Self-Hosted/wiki/How-It-Works) follows a message, attachment and call through your host.
* [Client compatibility and features](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features) explains missing sign-in options, uploads and version refusals.
* [Account and device recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery) helps users preserve access to encrypted history.
* [Community permissions and moderation](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation) covers member access inside the app.
* [Admin Console](https://github.com/Concord-Voice/Self-Hosted/wiki/Admin-Console) and [Host actions](https://github.com/Concord-Voice/Self-Hosted/wiki/Host-Actions) cover instance administration and approved host operations.

## Keep the installation running

* [Run the server](https://github.com/Concord-Voice/Self-Hosted/wiki/Running-the-Server) explains the wrapper, service health and planned shutdown.
* [Troubleshoot a failure](https://github.com/Concord-Voice/Self-Hosted/wiki/Troubleshooting) starts with the first failed check or the symptom your users see.
* [Protect the host](https://github.com/Concord-Voice/Self-Hosted/wiki/Security-Basics) covers credentials, administrative access and reporting.
* [Back up and recover](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery) covers the database, objects, configuration and the first sign-in after restore.
* [Verify and update a release](https://github.com/Concord-Voice/Self-Hosted/wiki/Verify-and-Update-a-Release) explains artifact provenance, the archive switch and recovery of a specific release pair.

For the app itself, see the [Desktop wiki](https://github.com/Concord-Voice/Desktop/wiki) or [Mobile wiki](https://github.com/Concord-Voice/Mobile/wiki).
