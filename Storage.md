Uploaded files and images go to object storage. The installer asks you to pick one of two modes.

## Bundled (the default)

The stack runs its own MinIO storage container on the same host. Nothing else to set up, and your files never leave the machine.
Back up its volume along with the database.

## Bring your own S3 (BYO S3)

Point the server at an S3-compatible bucket that you already run or rent. The installer asks for:

* Endpoint
* Region
* Bucket
* Access key and secret key
* Whether to use TLS to reach the endpoint

The installer hides the keys while you type them and in its review screen. It writes everything to the `.env` file at the repository root with `0600` permissions.
It does not test the bucket. The control plane checks it when the stack starts, so watch the first `up` and `health` closely.

## Rules for both modes

* **Pick once.** There is no migration between modes and no fallback from one to the other.
* In BYO S3 mode, the bundled MinIO stays off. The wrapper refuses to start if it finds the bundled MinIO for the same project running.
* Encrypted attachments stay encrypted in either mode. Profile images do not, so treat the bucket as private.
