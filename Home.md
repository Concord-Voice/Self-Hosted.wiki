Welcome to the Concord Voice Self-Hosted wiki!

Self-Hosted is the Concord Voice server. Install it on a machine that you control, and your community talks on your hardware.
It is the same server code that runs our hosted service. We do not keep a better version behind a paywall.

## Release status

[v0.3.0](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.3.0) is published on the [Releases page](https://github.com/Concord-Voice/Self-Hosted/releases) with its bundle, manifest and `SHA256SUMS`, for reading the source and checking the files. Installing it is not supported yet: fresh-host acceptance ([#74](https://github.com/Concord-Voice/Self-Hosted/issues/74)) has not passed.
Until it does, the installer is for testing only. Do not put a community you care about on it yet.

## Guides

* **[How it works](https://github.com/Concord-Voice/Self-Hosted/wiki/How-It-Works)** - The parts of the server and what each one can and cannot see.
* **[Planning your server](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server)** - Host, network, DNS, and firewall needs.
* **[Storage](https://github.com/Concord-Voice/Self-Hosted/wiki/Storage)** - Bundled storage, or your own S3-compatible bucket.
* **[TLS certificates](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates)** - Let's Encrypt, a certificate you already have, or self-signed for a home lab.
* **[Running the server](https://github.com/Concord-Voice/Self-Hosted/wiki/Running-the-Server)** - The `concord-selfhost` command: start, stop, status, logs, and health.
* **[Security basics](https://github.com/Concord-Voice/Self-Hosted/wiki/Security-Basics)** - What to lock down before you invite anyone.

## What is next?

This wiki still needs:

* Upgrade and backup procedures. These ship with the first verified release guide.
* Advanced hardening and user-safety guidance.

Looking for help with the app itself? See the [Desktop wiki](https://github.com/Concord-Voice/Desktop/wiki).
