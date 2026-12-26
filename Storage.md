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

## Provision an external bucket

1. Create a private bucket at your S3-compatible provider. Record its exact bucket name, endpoint and region.
2. Create a credential scoped to that bucket. Allow bucket checks, object listing, read, write, delete and the multipart operations your users need.
3. Choose `byo-s3` on the fresh install. Enter a bare endpoint host, optionally with its port. Select TLS separately.
4. Check the model and the control plane after startup. The control-plane client checks that the bucket exists. It tries to create the bucket if missing.
5. With a test account, upload an attachment. Open it on a second authorized device. Exercise a multipart upload if your client and server advertise it.
6. Verify the provider's backup and recovery procedure against test objects. Keep a recovery point that matches the application's database backup.

Precreating the bucket lets you scope the credential to that bucket. An account-wide storage administrator key gives the app more access than it needs.

## Check an upload refusal

Check the [per-file limit](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets#attachment-size) before changing bucket permissions. The same limit applies in both storage modes. If only large files fail, check [Desktop’s upload path](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Messages-and-Uploads#find-the-attachment-limit). A successful small upload does not exercise the chunked transfer path.

## Find a missing object

First check whether the symptom affects a previous upload or a new one. A new upload can succeed even when the provider restored a bucket from the wrong date. Check that the expected database record and the object both exist on the selected backend.

If a provider reports access denied, check the credentials, endpoint, region, bucket name and operations it allows. If a download succeeds but the client cannot open an encrypted attachment, repeat the test with an authorized recipient. The provider cannot supply a missing conversation key. Restore the paired data sets during a recovery rehearsal. [Backup coverage](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery)

## Know which images are private

| Object | Who handles its content |
| --- | --- |
| Chat attachment | The sending device encrypts the attachment. Authorized recipients use conversation keys to open it. The store holds ciphertext. |
| Avatar or banner | The control plane processes the image. The object store and its operator can read it. |
| Feedback screenshot | The feedback flow processes a readable image and embeds a retrievable image URL in the submitted report. Review the visible contents before filing. |

An attachment record points to a particular storage backend. Editing a bucket name does not rewrite records or copy their objects. Preserve that mapping during recovery. [Feedback implementation](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/feedback) · [Storage implementation](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/storage)
