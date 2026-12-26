A bug report goes to the GitHub repository the operator selected for this instance. Ask the operator who can read that repository before you send a report. Desktop’s [Known Issues](https://github.com/Concord-Voice/Feedback/issues/39) link opens the public Concord Voice tracker. It does not identify your instance’s destination.

**Redact screenshots before you attach them.** Desktop starts the upload when you select a file. Anyone who can reach the screenshot URL can view the image without signing in. This also applies when the GitHub repository is private.

For a suspected security issue, follow the [private reporting instructions](https://github.com/Concord-Voice/.github/blob/main/SECURITY.md). For a routine report, check [what Desktop shares](https://github.com/Concord-Voice/Desktop/wiki/Privacy-and-reporting#send-a-report-from-desktop) first.

## Send a report from Desktop

These steps cover [Desktop v0.6.3](https://github.com/Concord-Voice/Desktop/releases/tag/v0.6.3) and [Self-Hosted v0.6.0](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.6.0).

1. Check the selected server connection.
2. Open your user menu. Choose **Bug Report / Feature Request**.
3. Select **Bug Report** or **Feature Request**. Describe what happened and what you expected. Use an example without real account data.
4. For a bug, leave **Include diagnostic logs** off unless the report needs them. Select **What’s in the logs?** to review a preview. Check for private details before you opt in.
5. If an image helps, make a separate copy. Cover names, messages, addresses and codes. Select **Attach screenshots**. Bug reports accept up to four PNG, JPEG or WebP files, each up to 5 MiB.
6. Wait for uploads to finish. Review the report. Select **Submit Bug Report** or **Submit Feature Request**.
7. Look for **Thank you for the feedback!** and the issue link, if present. Ask the operator to verify delivery if the destination is private.

The server adds a pseudonymous reporter reference. It can link reports from the same person. Text, logs and visible image details can also identify you. Removing a thumbnail from a draft does not guarantee immediate deletion of uploaded bytes.

[Feedback confirmation](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/User/FeedbackModal.tsx) · [User menu](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/User/UserPopover.tsx) · [Feature request](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/User/FeatureRequestPanel.tsx) · [Report form](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/User/BugReportPanel.tsx) · [Screenshot upload](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/hooks/feedback/useFeedbackScreenshot.ts) · [Issue submission](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/feedback/handlers.go)

## Configure feedback on a fresh installation

The installer defaults to **no**. Leave feedback off until you can control access, handle removal requests and explain the destination to members. The installer supplies placeholders for the required runtime settings. The server then refuses reports, screenshot uploads and screenshot reads.

To enable reports on v0.6.0, complete these steps before inviting members.

1. Choose a GitHub repository you control. Enable issues. Review its readers, notifications and integrations.
2. Create a fine-grained personal access token (PAT) for that repository alone. Give it write permission for Issues.
3. In the fresh installer, answer **yes** to **Enable in-app feedback**. Enter the repository as `owner/repo` and use the hidden PAT prompt.
4. If you use unattended setup instead, put `CFG_FEEDBACK_ENABLED`, `CFG_FEEDBACK_REPO` and `CFG_FEEDBACK_PAT` in the [protected answers file](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets#prepare-an-unattended-answers-file).
5. After startup, submit a harmless test report with a test account. Omit logs and screenshots. Confirm that exactly one issue appears in the intended repository.
6. If you plan to accept images, test a synthetic screenshot separately. Check the issue image and the removal process before accepting real data.

For an existing installation, review the protected `FEEDBACK_REPO` and `FEEDBACK_PAT` settings. Do not rerun the fresh installer. Keep credentials out of issue bodies, shell history and shared diagnostics.

[Installer](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/install-selfhost.sh) · [Disabled mode](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/api/feedback_wiring.go) · [Production settings](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docker-compose.production.yml)

## Check a failed report

| Symptom | What to check |
| --- | --- |
| `feedback_disabled` with HTTP 503 | Confirm whether this instance accepts reports. Ask the operator for the approved alternative. |
| HTTP 429 | Wait before retrying. Bugs and requests share ten submission attempts per account per hour. Validation failures can count. A separate instance limit also applies. |
| HTTP 502 or no confirmation | Check the destination for an existing issue before retrying. Confirm that the repository accepts issues and that its credential still has access. |
| The issue appears without an image | Check `PUBLIC_MEDIA_BASE_URL`. Production Compose defaults to the HTTPS API origin. GitHub’s image proxy needs to reach that address. A private network can prevent retrieval. |
| Screenshot storage is unavailable | Check the [storage service](https://github.com/Concord-Voice/Self-Hosted/wiki/Storage) and the database. Try a text-only report after checking for duplicates. |

Keep private networks private. If GitHub cannot reach the image, use a redacted text description.

[Submission and image routes](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/api/router.go) · [Image access](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/media/handlers.go)

## How long a screenshot stays available

* **Pending upload.** The server stages the image in PostgreSQL. An abandoned pending upload expires after 72 hours. Cleanup and physical removal can take longer.
* **Submitted report.** The server preserves the screenshot for the issue. On Self-Hosted, the 72-hour pending limit does not remove submitted screenshots. They can remain until account erasure. A submission with an uncertain outcome can also retain an image.
* **Other copies.** Closing an issue cannot establish that every copy disappeared. For a removal request, check the original URL, storage, GitHub copies, notifications and backups. Track each result separately under [Data retention](https://github.com/Concord-Voice/Self-Hosted/wiki/Data-Retention).

## Changes after v0.6.0

The newer control plane supports GitHub App authentication as an alternative to a PAT. It rejects a configuration that sets both. The standard installer still asks for a PAT and production Compose still requires it. Use the instructions for your actual deployment.

The newer automatic expiry for copied screenshots applies only to the hosted service. The Self-Hosted worker leaves that setting off.

[Released screenshot lifecycle](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/feedbackscreenshots/service.go) · [Newer GitHub App configuration](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/pkg/config/config.go) · [Compose mapping](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docker-compose.production.yml) · [Worker selection](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/cmd/server/feedback_screenshots.go)
