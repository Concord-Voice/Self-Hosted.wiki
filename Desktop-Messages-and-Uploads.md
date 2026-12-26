If a message works but a file fails, try a small file in the same conversation. Ask a second member to open it. This checks delivery and access before you change the server.

## Create a group direct message

1. Open **Direct Messages** and select **Create Group DM**.
2. Search your friends by username or display name. Select at least one friend.
3. Enter a group name if you want one.
4. Check the selected count. Select **Create Group**.
5. Send a message. Ask another participant to read it and reply.

**Self-Hosted v0.6.0 allows 10 people in total.** You can select nine friends because you occupy one place. Desktop v0.6.3 reads `features.maxGroupDMMembers` when available. Without that field it uses 10. Installing a client that supports larger groups does not raise the server limit.

If a member cannot read new messages, check current membership and each participant’s Desktop version. Ask anyone on a version before 0.4.4 to [update Desktop](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Updates). Test a new message before you investigate older [encrypted history](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery).

On a phone, use [Mobile group controls](https://github.com/Concord-Voice/Mobile/wiki/Friends-and-direct-messages#start-a-group-dm). The December 26 Mobile build lets you select up to nine other people.

## Find the attachment limit

On a server with a custom limit, Desktop shows the limit and the default in a notice. After you dismiss it, open **Settings → Account → Subscription** to check it again. A different server or a changed limit can bring the notice back.

| What you see | What to check |
| --- | --- |
| A limit above or below 1 GiB | The operator can set a per-file limit for channels and direct messages. A paid plan cannot change it. |
| A 25 MiB limit after an upgrade | An older Compose file passes `26214400` bytes. Check the release files before you change the storage service. |
| Only large images fail | Desktop limits images it processes for metadata removal to 128 MiB, even with chunked uploads. Try a smaller export. |
| Other files above 128 MiB fail | Check `features.chunkedAttachmentUpload`. If Desktop cannot confirm support, it uses the single-request path with a 128 MiB ceiling. A smaller server limit still applies. |
| The upload succeeds but the recipient cannot open it | Compare a fresh upload with an older file. Check [object storage](https://github.com/Concord-Voice/Self-Hosted/wiki/Storage#find-a-missing-object) and the recipient’s conversation keys separately. |

If the transfer stops even though the file fits, check [upload budgets and retries](https://github.com/Concord-Voice/Self-Hosted/wiki/Storage#check-an-upload-refusal). If even a short text message fails with `message_storage_capacity`, check the [message ID limit](https://github.com/Concord-Voice/Self-Hosted/wiki/Message-Capacity) before removing any files.

**The file arrives but the phone will not open it.** Check the [Mobile preview and download limits](https://github.com/Concord-Voice/Mobile/wiki/Messages-and-attachments). Raising the server limit cannot change what the phone can open. For the sender, see [Desktop upload checks](https://github.com/Concord-Voice/Desktop/wiki/Sending-files-and-GIFs#check-the-file-limit).

### Check the server as an operator

1. Read the public [capabilities response](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features#read-what-this-instance-advertises).
2. Look for `attachmentMaxBytes` in `customizedSettings`. Its `value` and `default` fields use bytes. The server omits this entry at the default.
3. Compare it with [UPLOAD_MAX_SIZE](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets#attachment-size). Check the Compose file that came with your release.
4. If chunked uploads are unavailable, check object storage and Redis. Retest from the affected network.
5. Send a file within the limit. Confirm a second authorized user can download and open it.

## Copy an image from chat

Right-click a loaded image and select **Copy image**, or open it and use the copy button. Desktop places the decoded picture on the system clipboard as a PNG. An animated image produces a still frame. Check the destination before you paste a private image.

## If GIFs do not load

* **The GIF button is disabled.** Check `featureFlags.gifsEnabled` in `/api/v1/client/config`. If false, ask the operator to check the optional [KLIPY configuration](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets#service-identity-and-feature-settings). Desktop v0.6.3 fixes a configuration request that could leave the picker unavailable.
* **The picker opens but previews are blank.** Recheck the approved API address and certificate. Test another search with a current Desktop build. A GIF search and a private attachment use different services.
* **A GIF waits for a click.** Check **Load GIFs from KLIPY automatically** under **Content Safety**. This is a personal preference.
* **A shared link shows no preview.** Check the member’s [link preview policy](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Invites-and-Link-Previews).

[Server group limits](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/dm/handlers.go) · [Desktop group size](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/stores/ui/clientConfigStore.ts) · [Image checks](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/hooks/messaging/useFileUpload.ts) · [Upload limits](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/utils/policy/entitlementLimits.ts) · [Limit notice](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/ui/ServerSettingsNotice.tsx) · [Clipboard behavior](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/utils/ui/clipboard.ts) · [GIF availability](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/clientconfig/handlers.go) · [GIF previews](https://github.com/Concord-Voice/Desktop/pull/364) · [Configuration fix](https://github.com/Concord-Voice/Desktop/releases/tag/v0.6.3)

## Changes after Self-Hosted v0.6.0

* **A pinned message has no file.** Open the original DM. If it shows the attachment, check the server release before uploading the file again. A [newer server change](https://github.com/Concord-Voice/Self-Hosted/pull/376) returns attachments with pinned DM messages.
* **A group icon looks old.** Compare the conversation on a second client. Newer servers [notify clients when the conversation changes](https://github.com/Concord-Voice/Self-Hosted/pull/844). Clients can also recheck saved images without downloading the same bytes again.
* **A personal conversation changed after migration.** [Migration 000268](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/migrations/README.md) keeps the oldest personal conversation marked as personal. It clears duplicate markers and keeps the conversations and messages. For duplicate friendship records, a block takes priority over an accepted friendship, which takes priority over a pending request. Operators should preserve a backup before updating. Reversing the migration cannot rebuild the old records.
