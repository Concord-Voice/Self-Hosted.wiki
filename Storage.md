Uploaded files and images go to object storage. The installer asks you to pick one of two modes.

## Bundled (the default)

The stack runs its own MinIO storage container on the same host. The control plane uses the internal MinIO endpoint. The server keeps the objects on its MinIO volume until clients retrieve them.
The wrapper includes that volume in its backup.

## Bring your own S3 (BYO S3)

Point the server at an S3-compatible bucket that you already run or rent. Prepare these values before the wizard runs.

* A bare endpoint host, optionally with a port
* Region, if your provider requires one
* Bucket
* Access key and secret key
* Whether to use TLS to reach the endpoint

The installer hides the keys during entry and review. It writes them to the root `.env` with mode `0600`.
It does not test the bucket. The control plane checks it when the stack starts, so watch the first `up` and `health` closely.

## Rules for both modes

* **Pick once.** There is no migration between modes and no fallback from one to the other.
* In BYO S3 mode, the bundled MinIO stays off. The wrapper refuses to start if it finds the bundled MinIO for the same project running.
* Encrypted attachments stay encrypted in either mode. The server can read profile images. Keep the bucket private.

Provision a bucket in your provider account before startup. Give the application credential access to check the bucket and manage its objects, including multipart uploads. Configure backups at the provider. The wrapper excludes an external bucket from its backup. [Configuration and secrets](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets) · [Object storage client](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/storage/client.go)
