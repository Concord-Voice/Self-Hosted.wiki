Welcome to the Concord Voice Self-Hosted wiki!

Self-Hosted is the Concord Voice server. Install it on a machine that you control, and your community talks on your hardware.
It is the same server code that runs our hosted service.

## Start here

1. Read the [README](https://github.com/Concord-Voice/Self-Hosted#readme) for what the server includes.
2. Run `infrastructure/deploy/install-selfhost.sh` on a fresh host.
3. Use the `concord-selfhost` wrapper to start, stop, and check the stack.

The installer supports fresh installations only. It asks where to keep uploaded files: on the bundled storage, or in your own S3-compatible bucket.

## What is next?

This wiki still needs:

* Self-hosting requirements and a deployment checklist.
* Bring your own S3 (BYOS3) storage guidance.
* Advanced self-hosting, hardening, and user-safety guidance.

Looking for help with the app itself? See the [Desktop wiki](https://github.com/Concord-Voice/Desktop/wiki).
