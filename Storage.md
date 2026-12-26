Uploaded files and images go to object storage. The installer asks you to pick one of two modes.

## Bundled (the default)

The stack runs its own MinIO storage container on the same host. The control plane uses the internal MinIO endpoint. Downloading a file leaves the stored copy in place. The wrapper includes the MinIO volume in its backup.

Use the [MinIO image pinned by the release](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docker-compose.yml). After an upgrade, open an old attachment and send a new one. Confirm both from another authorized device. A healthy container alone cannot verify the files.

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

## Provision an external bucket

1. Create a private bucket for this installation at your S3-compatible provider. Record its exact bucket name, endpoint and region.
2. Create a credential scoped to that bucket. Allow bucket checks, object listing, read, write, delete and the multipart operations your users need.
3. Choose [`byo-s3`](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets#storage) on the fresh install. Enter a bare endpoint host, optionally with its port. Keep TLS on for public endpoints.
4. Check the model and the control plane after startup. The control-plane client checks that the bucket exists. It tries to create the bucket if missing.
5. With a test account, upload an attachment. Open it on a second authorized device. Exercise a multipart upload if your client and server advertise it.
6. Verify the provider's backup and recovery procedure against test objects. Keep a recovery point that matches the application's database backup. The wrapper excludes external objects.

The [storage client](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/storage/client.go#L136-L231) also tries to set the bucket rule `abort-incomplete-multipart` at startup. This rule tells the provider to cancel unfinished multipart uploads after one day. A dedicated bucket keeps this rule separate from other applications. If the provider refuses the rule, the server logs a warning and continues. The [hourly cleanup](#check-when-storage-space-returns) still runs.

## Check an upload refusal

Check the [per-file limit](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets#attachment-size) before changing bucket permissions. The same limit applies in both storage modes. If only large files fail, check [Desktop’s upload path](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Messages-and-Uploads#find-the-attachment-limit). A successful small upload does not exercise the chunked transfer path.

### Why does a file below 1 GiB get HTTP 413?

The [v0.6.0 nginx site](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/nginx/concordvoice.conf#L343-L350) caps each request under `/api/v1/media/upload/` at `40M`. That includes request overhead. A client can send a larger file in smaller requests. Check [chunked upload support](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Messages-and-Uploads#check-the-server-as-an-operator) and any additional proxy limits before changing the server file limit.

### When a file fits but the transfer stops

In v0.6.0, chunked uploads have separate per-user limits. Check the reason before changing the per-file limit.

| Symptom | What to do |
| --- | --- |
| **Too many concurrent uploads** | Each account can have three open upload sessions. Let a transfer finish or cancel one before retrying. |
| **Upload byte budget exhausted** | Wait for the ten-minute budget to recover. The server reserves the declared file size when each session starts. |
| An interrupted upload no longer resumes | Each chunk renews a 30-minute window. The session expires after two hours at most. Start a fresh transfer after expiry. |

The ten-minute budget is the larger of 4 GiB and four times the configured per-file limit. For example, a 2 GiB limit gives each account an 8 GiB budget. Lowering the file limit below 1 GiB leaves the budget at 4 GiB.

Monitor the database disk and the object store separately. The control plane checks its own root filesystem and warns at 60% and 75% use. It cannot measure space in your external bucket. It does not block writes at those thresholds. A full disk can still interrupt uploads and database writes.

[Upload limits and responses](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/media/upload_session.go) · [Disk warnings](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/media/disk_watermark.go)

## Find a missing object

First check whether the symptom affects a previous upload or a new one. A new upload can succeed even when the provider restored a bucket from the wrong date. Check that the expected database record and the object both exist on the selected backend.

If a provider reports access denied, check the credentials, endpoint, region, bucket name and operations it allows. If a download succeeds but the client cannot open an encrypted attachment, repeat the test with an authorized recipient. The provider cannot supply a missing conversation key. Compare the [Desktop](https://github.com/Concord-Voice/Desktop/wiki/Sending-files-and-GIFs) and [Mobile](https://github.com/Concord-Voice/Mobile/wiki/Messages-and-attachments) file instructions for the affected device. Restore the paired data sets during a recovery rehearsal. [Backup coverage](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery)

## Check when storage space returns

After a purge, check the conversation first. Then verify removal of the file on the backend that holds it. A surviving reference, an incomplete transfer or a provider snapshot can explain why disk use stays high.

| What remains | Cleanup behavior in v0.6.0 |
| --- | --- |
| A file from a purged message | A worker processes queued deletions. A fallback check runs every 15 minutes and skips the first five minutes after deletion. |
| Parts of an incomplete upload | An hourly worker checks uploads older than two hours and 30 minutes. |
| An attachment or feedback screenshot without a database record | A daily scan considers eligible objects at least 24 hours old. It excludes fixed image keys that other records can still reference. |

These intervals describe when workers check for files. A retry can delay deletion. Check for failed operations, old object versions and external backups before reporting completion. Never remove objects solely because of their age.

[Attachment cleanup](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/purge/reaper.go) · [Incomplete uploads](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/media/upload_session_sweeper.go) · [Orphan scan](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/media/orphan_reaper.go) · [Data retention](https://github.com/Concord-Voice/Self-Hosted/wiki/Data-Retention)

## Know which images are private

| Object | Who handles its content |
| --- | --- |
| Chat attachment | The sending device encrypts the attachment. Authorized recipients use conversation keys to open it. The store holds ciphertext. |
| Avatar or banner | The control plane processes the image. The object store and its operator can read it. |
| Feedback screenshot | Anyone who can reach the image URL can read the screenshot. [Redact it before attaching it](https://github.com/Concord-Voice/Self-Hosted/wiki/Feedback-and-Screenshots). |

The chat attachment limit does not change image limits. On v0.6.0, the server allows profile avatars up to 8 MiB and profile banners up to 10 MiB. Community icons and banners have an 8 MiB limit each. The server accepts animated GIF community icons on Self-Hosted. Feedback screenshots have a separate 5 MiB limit each.

[Profile limits](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/entitlements/entitlements.go) · [Community limits](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/entitlements/server_entitlements.go) · [Image processing](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/media/handlers.go)

An attachment record points to a particular storage backend. Editing a bucket name does not rewrite records or copy their objects. Preserve that mapping during recovery. [Feedback implementation](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/feedback) · [Storage implementation](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal/storage)

## Changes after v0.6.0

Newer server builds can return HTTP 304 when the client already has the current image. A matching `ETag` lets the client reuse its copy. For a missing image, distinguish that response from HTTP 404 before you investigate the bucket.

Newer builds also handle custom server emoji as separate image assets. Check server and client support before you expect those controls in Desktop.

[Image responses](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/media/handlers.go) · [Custom emoji](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/media/emoji.go)
