An old message can still belong in a conversation after its delivery logs should have expired. Decide what to keep by record type. Include the copies in backups, support tools and external services.

## Set the retention schedule

The [December 26 Self-Hosted policy](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docs/policies/data-retention.md) arrived after v0.6.0. It sets operator targets. **Installing the server does not enforce every deadline.** Check your configuration and actual deletion times before making commitments to members.

| Record | Policy target | What to verify |
| --- | --- | --- |
| Conversations and linked files | No default age limit. Apply expiration, deletion, purge and access decisions. | Check the last valid reference before removing a stored file. |
| Ordinary operational data | Keep only what you need, up to **45 days from the event**. Honor shorter limits. | Check the oldest retained event across files, databases, exports and collectors. |
| Recovery copies | Keep each copy for at most **30 days from capture**. Include provider snapshots. | A new location does not restart the clock. The wrapper’s 24-archive limit does not prune old files. |
| Feedback and diagnostics | Keep the minimum necessary for up to **45 days from submission**. Address withdrawals sooner. | [Submitted screenshots](https://github.com/Concord-Voice/Self-Hosted/wiki/Feedback-and-Screenshots) can outlive this target. Check issue links, notifications and stored images. |
| Active credentials, revocations, sanctions and pending work | Keep only essential state. | Review failures promptly. Review pending work by day 45. Preserve required safeguards while you resolve it. |

For each store, name the responsible person, purpose, permitted readers, cutoff, removal method and verification step. Justify any exception separately. Record a review date. Restrict any retained copy to its stated purpose.

## Explain message expiration to members

In Self-Hosted v0.6.0, a [message timer](https://github.com/Concord-Voice/Desktop/wiki/Keeping-and-removing-messages#set-a-message-timer) supports four periods. Choose **1 hour, 1 day, 7 days or 30 days**. Check whether the change applies only to new messages or also to eligible existing ones. A shorter retention period can require additional verification.

* **Pinned messages** normally stay. Check whether the action explicitly includes pins.
* **Turning off a timer** can leave pending expiration dates in place. Check whether the action clears those dates.
* **Clearing one person’s DM view** can hide messages from that person while other participants still see them.
* **Expired messages and stored files** have separate cleanup steps. The expiration worker runs at five-minute intervals. A backlog or storage retry can delay removal.

For an isolated test, use disposable accounts and a test channel. Check one pinned and one ordinary message. Compare both recipients’ views after expiration. Check the [stored objects](https://github.com/Concord-Voice/Self-Hosted/wiki/Storage#check-when-storage-space-returns) separately.

[Expiration and purge options](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/api/openapi.yaml) · [Expiration worker](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/expiration/sweeper.go) · [DM cleanup](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/dm/clear_reap_sweeper.go)

## Distinguish Activity History from moderation records

[Activity History in Desktop](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-Privacy#activity-history) requires operator configuration and individual consent. Recording starts with the next Custom Status change. The operator can read these intervals, status text and emoji. They lack end-to-end encryption.

A server can [advertise support](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/api/server-capabilities.md#activity-history-support-state) even when Settings shows Activity History as unavailable. Check `ACTIVITY_HISTORY_OPERATOR_NAME` and `ACTIVITY_HISTORY_PRIVACY_POLICY_URL` in the [server configuration](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets). If the disclosure changes, new recording pauses until the member reviews the terms again.

The default is 30 days. Members can choose 7, 30, 90 or 365 days. Access ends at the cutoff. Daily cleanup normally removes expired rows within 24 hours. Withdrawal stops recording and starts deletion. Check backup copies separately.

**Member activity dates** in [newer server builds](https://github.com/Concord-Voice/Self-Hosted/wiki/Member-Activity-and-Pruning) serve a different purpose. Authorized moderators can check recent activity for the current membership. Those dates do not give moderators access to a member’s private Activity History.

[Consent disclosure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/presencehistory/disclosure.go) · [Activity History settings](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/presencehistory/service.go)

## Check an account erasure request

Before [erasing an account](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery#if-the-account-says-erasure-is-in-progress), check which communities the person owns. Deleting an owned community can remove other people’s content. Account deletion can also remove authored messages and uploads. The reviewed API cannot record a choice to keep or purge authored history.

These are responses from the Self-Hosted v0.6.0 API. [Desktop v0.6.3](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery#if-the-account-says-erasure-is-in-progress) shows one message for all HTTP 503 responses. Check the account state before you advise a member to try again.

| Server response | Meaning |
| --- | --- |
| HTTP 202 with `email_confirmation_required` | The account still exists. The member must complete email confirmation. |
| HTTP 202 with `erasure_in_progress` | The server disabled the account, revoked access and queued the remaining work. |
| HTTP 204 | The server reports account erasure. Check storage cleanup, external copies and backups separately. |
| HTTP 503 with “Your account was deleted.” | The account is gone. Presence updates still need attention. Other 503 responses can occur before deletion. |
| HTTP 500 with `access token revocation failed` | Check the account, the erasure job and access revocation before any retry. Erasure may already have started or finished. |

An identifier can remain reserved after a message disappears. For example, the server reserves message IDs to prevent reuse. An ID reservation alone does not mean the message body remains.

[Erasure responses](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/privacy/handler.go) · [Erasure work](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/users/delete_account.go) · [Message ID records](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/migrations/000206_message_id_reservations.up.sql)

## Review logs and verify disposal

1. Check nginx, service logs, security-event files, the host journal and any collectors. Include exported diagnostics.
2. Prefer event type, component, approximate time, result and count. Exclude message text, credentials, raw addresses, contact details and request bodies from routine reports.
3. Check the oldest surviving entry in each destination. A file-size limit or rotation count cannot prove an age limit.
4. When a deadline passes, verify that normal reads and links stop working. Check deletion jobs, replicas, object versions, provider copies and exports.
5. Record the oldest overdue item, outstanding count and next check. Keep personal values out of the report.
6. Before reopening a [restored installation](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery), reconcile later deletions, withdrawn consent, sanctions and revoked access. Keep it isolated if you cannot verify those changes.

For example, a backup from Monday can contain a message purged on Tuesday. If you restore it on Friday, verify Tuesday’s purge before members reconnect.

[Log inventory](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docs/policies/data-retention.md#audit-and-logs) · [Disposal checklist](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docs/policies/data-retention.md#verify-disposal-and-restore)
