Run a Concord Voice instance for your community. Start with the [server release guide](https://github.com/Concord-Voice/Self-Hosted/wiki/Server-Release-Guide) for a new installation or upgrade. If the server is already online, go to [Desktop sign-in](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In) or [troubleshooting](https://github.com/Concord-Voice/Self-Hosted/wiki/Troubleshooting).

## Release status

| Published build | What to check before you start |
| --- | --- |
| [Self-Hosted v0.6.0](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.6.0) · December 23, 2026 | Use the matching archive, manifest, checksums and software inventory. Review the [upgrade steps](https://github.com/Concord-Voice/Self-Hosted/wiki/Verify-and-Update-a-Release) before you change an existing installation. |
| [Desktop v0.6.3](https://github.com/Concord-Voice/Desktop/releases/tag/v0.6.3) · December 26, 2026 | Check **Settings → About & Updates → Client Info → App Version**. This build corrects configuration requests that could leave the GIF picker unavailable. |

**Before you upgrade to Self-Hosted v0.6.0**, ask members with Desktop versions older than 0.4.4 to update. Those versions cannot send channel or conversation encryption keys on this release. Use the matching Compose file to avoid an unintended 25 MiB attachment limit.

The v0.6.0 test verified a fresh installation and the upgrade from v0.5.0 on a disposable guest. [Check the test results](https://github.com/Concord-Voice/Self-Hosted/wiki/Server-Release-Guide#what-the-release-tests-covered) before planning recovery. That run did not verify rollback to v0.5.0 or access from the public internet.

## Run your first server

1. [Plan the host and network](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server). Choose the DNS names, IPv4 address and ingress rules.
2. [Prepare the configuration and secrets](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets). Pick a [storage mode](https://github.com/Concord-Voice/Self-Hosted/wiki/Storage) and [certificate mode](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates).
3. [Rehearse the first install](https://github.com/Concord-Voice/Self-Hosted/wiki/First-Server-Rehearsal). Check the host, connect two test clients and verify mail, messages and calls.
4. [Check voice and TURN](https://github.com/Concord-Voice/Self-Hosted/wiki/Voice-and-TURN-Checks) from another network. Confirm the route and audio in both directions.

## Connect with Desktop or Mobile

Give each member your HTTPS API address, such as `https://api.example.org`. A community invite leaves that address out. If you want to join someone else’s community, ask for both.

* [Install Desktop](https://github.com/Concord-Voice/Desktop/wiki/Installing) and [connect to your service](https://github.com/Concord-Voice/Desktop/wiki/Connecting-to-a-Self-Hosted-Server).
* [Check the Mobile build](https://github.com/Concord-Voice/Mobile/wiki/Home) and [sign in on a phone](https://github.com/Concord-Voice/Mobile/wiki/Sign-in-and-saved-sessions). For setup or sign-in problems, [compare the client and server](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features#desktop-works-but-mobile-cannot-connect).

If Mobile offers **Upgrade to Argon2id**, [check the history warning](https://github.com/Concord-Voice/Mobile/wiki/Account-access-and-recovery#before-you-upgrade-a-key-format). On v0.6.0 and source `266475e`, members should keep using their password.

### Desktop tasks

* [Sign in and set up verification](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In) covers the server address, email verification and second factors.
* [Update Desktop](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Updates) explains channels, startup updates and version checks.
* [Send messages and files](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Messages-and-Uploads) covers group size, upload limits, copied images and GIFs.
* [Invite people and control link previews](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Invites-and-Link-Previews) covers invite links, discovery and privacy choices.
* [Join a call and share a screen](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Voice-and-Screen-Sharing) covers microphone recovery, app audio and connection checks.

## Help your community

* [How it works](https://github.com/Concord-Voice/Self-Hosted/wiki/How-It-Works) follows a message, attachment and call through your host.
* [Client compatibility and features](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features) explains missing sign-in options, uploads and version refusals.
* [Account and device recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery) helps users preserve access to encrypted history.
* [Community permissions and moderation](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation) covers member access inside the app.
* [Admin Console](https://github.com/Concord-Voice/Self-Hosted/wiki/Admin-Console) and [Host actions](https://github.com/Concord-Voice/Self-Hosted/wiki/Host-Actions) cover instance administration and approved host operations.

## Choose optional features

* [Phone verification](https://github.com/Concord-Voice/Self-Hosted/wiki/Phone-Verification) covers provider setup, consent, testing and disabling delivery.
* [Feedback and screenshots](https://github.com/Concord-Voice/Self-Hosted/wiki/Feedback-and-Screenshots) explains where reports go and who can see an image.
* [Account-key authority](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-Key-Authority) covers separate setup, renewal and recovery for installations that use it.
* [Member activity and pruning](https://github.com/Concord-Voice/Self-Hosted/wiki/Member-Activity-and-Pruning) covers newer source builds. These controls came after v0.6.0.

## Keep the installation running

* [Run the server](https://github.com/Concord-Voice/Self-Hosted/wiki/Running-the-Server) explains the wrapper, service health and planned shutdown.
* [Troubleshoot a failure](https://github.com/Concord-Voice/Self-Hosted/wiki/Troubleshooting) starts with the first failed check or the symptom your users see.
* [Check message capacity](https://github.com/Concord-Voice/Self-Hosted/wiki/Message-Capacity) explains HTTP 507 and why deleting messages does not restore the allowance.
* [Review data retention](https://github.com/Concord-Voice/Self-Hosted/wiki/Data-Retention) covers expiration, account erasure, logs and backup copies.
* [Protect the host](https://github.com/Concord-Voice/Self-Hosted/wiki/Security-Basics) covers credentials, administrative access and reporting.
* [Back up and recover](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery) covers the database, objects, configuration and the first sign-in after restore.
* [Verify and update a release](https://github.com/Concord-Voice/Self-Hosted/wiki/Verify-and-Update-a-Release) covers file checks, the archive switch and recovery for specific releases.

For custom clients and proxies, see [Client and API integration](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-and-API-Integration).

[Documentation notices](https://github.com/Concord-Voice/Self-Hosted/wiki/NOTICE)
