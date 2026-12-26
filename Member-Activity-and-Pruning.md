**Source builds only.** These controls came after Self-Hosted v0.6.0 and Desktop v0.6.3. The released [member list](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation#give-someone-a-role) still supports role assignments.

A moderator can review inactive members before deciding whom to remove. **Pruning is off by default.** The server can show activity dates while keeping removal disabled.

## Choose what to measure

| Field | What changes it | What it cannot tell you |
| --- | --- | --- |
| **Last Server Activity** | A community channel message or an accepted voice join during this membership. | Who reads without posting. Reactions, edits, private messages and private calls do not count. |
| **Last visibly online** | Public Online or Do Not Disturb presence. | Whether someone used the app while Invisible. Invisible looks like Offline to other members. |

For example, a member can send a message while Invisible. That advances **Last Server Activity** without advancing **Last visibly online**. Use the first measure to review participation in this community.

**Unknown** means the server has no qualifying date. The server excludes these members from pruning. The dates cover the current membership across all channels. They omit channel names, message content and call details. Leaving ends that activity record. A member’s personal [Activity History](https://github.com/Concord-Voice/Self-Hosted/wiki/Data-Retention#distinguish-activity-history-from-moderation-records) setting is separate.

## Check the moderator’s permissions

Use [Server Settings → Roles](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation). Only grant **View Member Activity** to people who need dates across the whole community. Channel and category overrides cannot grant it.

| Task | Required server permissions |
| --- | --- |
| See join and account creation dates in **Members** | **Assign Roles**, **Kick Members** or **View Member Activity** |
| Change role assignments | **Assign Roles** |
| See activity dates | **View Member Activity** |
| Preview removals, confirm a selection or read its result | Both **View Member Activity** and **Kick Members** |

## Review a batch

The [Desktop member list](https://github.com/Concord-Voice/Desktop/wiki/Managing-a-community#review-inactive-members) has its own filters. A roster filter does not limit the preview. Review the names even if you filtered the list first.

1. Open **Server Settings → Members**. If you lack **Manage Server**, use **Members** in the server menu.
2. Select **Prune members…**. Under **Criterion**, choose the activity measure.
3. Under **Inactive for**, choose an available period. Select **Preview members**.
4. Check the cutoff, expiry time and candidate names. A preview changes no memberships.
5. Select only the people you intend to remove. Verify the count on the removal button before you confirm.
6. Review each result. The server does not start another batch automatically.

The server calculates the cutoff in UTC. It supports 7, 15, 30, 60 or 90 days, six calendar months or one year. If the date does not exist in the earlier month, the server uses that month’s last day.

Both the join date and the selected activity date must precede the cutoff. The preview lists up to 25 of the oldest qualifying records. It expires after five minutes. You cannot remove yourself, the owner or Administrators. Unless you own the community, you also cannot prune members of equal or higher rank.

The server checks membership, permissions, rank, activity and presence again at confirmation. It protects visibly online members and anyone in server voice, including rooms you cannot see. A person on the original list can therefore stay in the community.

**Removal ends membership.** It keeps the account, messages and files. It does not ban the member.

## If confirmation stops

Select **Check status** in the same session. The receipt belongs to the moderator and session that requested the preview. The status check never starts removals. The server retains confirmed results for 24 hours.

| Result | What to do |
| --- | --- |
| Preview still unconfirmed | Review and select members again. Request a fresh preview if it expired. |
| Processing or removal unconfirmed | Check status again before taking further action. Do not repeat the removal. |
| Removed, delivery pending | Membership has ended. Check the roster and delivery of access changes separately. |
| Kept or failed | Check current membership, rank, activity and permissions before another preview. |

The server limits removal work to 25 selected members per moderator per minute. An expired preview, a changed membership or a gap in observation can invalidate an earlier selection.

[Desktop controls](https://github.com/Concord-Voice/Desktop/blob/7fbf8762581f31f30405200ae539c0ada0cb7a6a/desktop/src/renderer/components/Servers/MemberPruneDialog.tsx) · [Member management API](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docs/api/member-management.md) · [Confirmation checks](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/members/prune_fence.go)

## Check availability as an operator

Use synthetic accounts and a disposable database for rehearsal. Keep pruning off during a mixed-version rollout, with multiple serving control planes or when you cannot confirm the writer count.

1. Verify that the compatible control plane applied migration `000267_server_member_management` as part of its normal migration sequence.
2. Check `GET /api/v1/server/capabilities`. A value of `1` for `features.memberManagement` indicates support for the extra roster data.
3. With a synthetic moderator, check `GET /api/v1/servers/{id}/member-management`. Confirm that `can_view_activity` and the returned dates match that account’s permissions.
4. For a pruning rehearsal, first verify that exactly one compatible control plane serves the instance.
5. Set `CONCORD_MEMBER_ACTIVITY_SINGLE_WRITER_PRUNING_ENABLED=true` in that process’s environment at startup. The Compose files at this revision do not forward this setting automatically from the project environment.
6. Check `prune_bases` and the corresponding `coverage` entries in the management response. Each measure needs a fresh interval and an available entry in `periods`.
7. Once a period qualifies, preview synthetic members. Confirm that the roster stays unchanged.
8. In the disposable installation only, confirm one selected test account. Check the receipt, membership, channel and voice access, audit entry and client refresh separately.

**Dates appear without the button.** Check the moderator’s two permissions and whether `prune_bases` is empty. A failed PostgreSQL writer lease can leave dates available. Check the control-plane log for `member_activity_lease`.

**No period is available.** The first option requires seven continuous days. The service does not backfill coverage from older dates. A restart, lost observations or an expired lease interrupts coverage. Check `observed_since`, `fresh_until` and `periods` for the selected measure.

**Before a rollback**, pause new removals and reconcile outstanding results. Disable the single-writer setting for the next start. Keep migration `000267` while activity, coverage, previews or receipts exist. Its rollback refuses to discard these records. The next startup resets the observation interval.

[Rollout runbook](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docs/runbooks/member-activity-pruning.md) · [Writer and coverage](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/memberactivity/service.go) · [Compose configuration](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docker-compose.yml) · [Rollback checks](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/migrations/000267_server_member_management.down.sql)
