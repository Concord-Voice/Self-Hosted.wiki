Use [Desktop’s community settings](https://github.com/Concord-Voice/Desktop/wiki/Managing-a-community) to change who can join a channel, speak or manage a community. The [Admin Console](https://github.com/Concord-Voice/Self-Hosted/wiki/Admin-Console) uses a separate account for instance administration.

These steps cover Desktop v0.6.3 with Self-Hosted v0.6.0. The sections marked **Source builds** describe later changes.

## Pick the right control in Desktop

Right-click the server icon and choose **Server Settings**. Desktop v0.6.3 shows this option to members with **Manage Server**. Individual sections can require additional permissions.

| Task | Where to go |
| --- | --- |
| Change the server name, icon or banner | **General → Server Info**. Select **Save Changes**. The server can read the images when it processes them. |
| Set a community badge | **General → Server Tag**. Enter 2 to 5 characters without spaces or markup. Choose an icon and accent color. Select **Save Changes**. |
| Invite people, list the community or control link previews | See [Desktop invites and link previews](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Invites-and-Link-Previews). |
| Change what a role can do | **Roles** requires **Manage Roles**. Changes apply to everyone with that role. |
| Give a person an existing role | **Members → Member List** requires **Assign Roles**. |
| Change access to one room or a group of rooms | Right-click the channel or category. Select **Channel Permissions** or **Category Permissions**. |

The self-hosted tier includes server tags and custom invite links. Desktop hides **Server Boost** for this tier. If you cannot find the tag editor, check [client and server compatibility](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features).

A member can choose one **Server Tag Badge** in **Settings → Account → Profile Information**. The badge appears beside their name across communities, direct messages and member lists. Select **None (no badge)** and **Save Changes** to stop displaying it.

[Server settings](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Servers/ServerSettingsPage.tsx) · [Badge choices](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Profile/ServerTagBadgePicker.tsx) · [Self-hosted features](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/entitlements/server_entitlements.go)

## Give someone a role

1. In **Server Settings → Roles**, select the role and review its **Permissions**.
2. If you change the permissions, select **Save Role**.
3. In **Members**, type at least three characters in **Search members**.
4. In the person's row, select **+ Add Role** and choose the role.
5. Check that the role appears beside the member. To remove it, select the **×** on the role.

If a change requires verification, complete the prompt. If you leave to set up verification, return and repeat the action. Read any refusal beside the member's name.

The default role stays with every member. Desktop omits it and roles the person already has from the menu. The server checks role rank on assignment. If a role assignment fails, check your rank and the role’s channel overrides. You need the permissions the role grants in each affected channel. Check any inactive voice permissions too.

[Role editor](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Servers/RoleEditorPanel.tsx) · [Member list](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Servers/MemberListPanel.tsx) · [Role checks](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/rbac/handlers.go)

## Give one channel different rules

1. Open **Channel Permissions**. Check **Sync with category permissions** if the channel has a parent category.
2. If sync is on, edit **Category Permissions** to change all synced channels. For a single exception, ask a server manager to turn off sync for that channel.
3. Under **Who this applies to**, select an existing role or member. For a new rule, select **+ Add role or member** and choose the target.
4. Set each relevant permission to **Allow**, **Inherit** or **Deny**. **Inherit** leaves that decision to the other applicable rules.
5. If **Settings that no longer apply here** appears, review which settings the next save will remove.
6. Select **Save**. Test with a regular member. Channel overrides do not restrict the owner or an Administrator.

**The editor omits some controls.** Text and bulletin channels offer text permissions. Voice channels also have text controls for their chat. A category can contain both sets. Change server-wide privileges such as **Assign Roles** and **Kick Members** in **Roles**.

**You cannot find Manage Permissions.** Desktop hides the role setting until the server reports support for channel-specific management. Older servers require server-wide **Manage Channels**. With delegated channel access, you cannot change category sync or edit a role at or above your rank.

**The server refuses a delegated change.** With **Manage Permissions** on one channel, you can change only permissions you hold there. You must outrank the target. You cannot edit your own row, increase your access or change a row with management privileges. Ask a server manager to review such a rule.

**Two roles disagree.** The server combines base roles, then applies role grants followed by role denials for the channel. A role denial wins at that stage. Member grants come next and member denials come last.

[Channel editor](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Channels/ChannelSettingsModal.tsx) · [Override controls](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Permissions/OverridePanel.tsx) · [Channel management](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/utils/policy/channelManagement.ts) · [Permission sets](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/rbac/types.go) · [Resolver](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/rbac/resolver.go)

## Keep a voice channel’s chat private

The chat takes its permissions from the voice channel. **View Voice Channels** controls chat visibility even for members who never join the call. To restrict posting, change **Send Messages** on the voice channel. To hide both the room and its chat, deny **View Voice Channels** there.

**Before upgrading across migration `000210`**, review any separate chat denials. The upgrade removes the chat’s independent overrides and sync. A former **View Text Channels** denial on the chat no longer protects it.

1. Rehearse the upgrade with a copy of the installation. Use the [migration runbook](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-backup-restore.md) to list the removed denials.
2. Apply the required restrictions on the voice channel, or its parent category for synced rooms.
3. Test visibility with both an allowed and a restricted account before reopening access.

Keep the migration receipts. Never start an older server against this updated schema. For rollback, use the matched pre-upgrade captures and a fresh database. See [Backups and recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery).

[Voice chat rules](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/rbac/linked_chat.go) · [Delegated overrides](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/rbac/override_delegation.go)

## Diagnose a voice moderation refusal

For a member who cannot publish, check **View Voice Channels** and **Join Voice** first. Self-Hosted v0.6.0 requires both **Video** and **Screen Share** for camera or screen video. Microphone and shared sound require **Speak**. See [Desktop voice and screen sharing](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Voice-and-Screen-Sharing).

For a moderator, first identify the action. Session controls and persistent server controls use different permissions.

| Action | Where the server checks the moderator |
| --- | --- |
| Session mute or deafen | **Mute Members** or **Deafen Members** in each visible room where the member has a session. |
| Disconnect someone | **Move Members** in every visible voice channel where the member has a session. |
| Revoke temporary access | **Move Members** in the named voice channel. |
| Move someone | **Move Members** in every visible source room and the destination. The moderator also needs **View Voice Channels** and **Join Voice** at the destination. |
| Persistent server mute or deafen, including removal | The corresponding server permission and rank. A denial in a visible room where the member has a session can block the action. |

Voice moderators normally reach other members of equal or lower rank. To act on a higher rank, they also need **Mute any rank**, **Deafen any rank** or **Move any rank**. An **any rank** grant can extend the matching action to the owner. Kicks, bans and timeouts still use stricter rank checks.

Only the owner or an Administrator can change the **any rank** options. Turning off the main permission leaves its option inactive. Turning the permission back on can restore that reach. Review roles after migration `000211`. On first upgrade, existing roles with **Move Members** also get **Move any rank**. Channel and category overrides do not receive it automatically.

**A member returns with restrictions.** From migration `000213`, server mute, server deafen and unexpired timeouts survive departure, kicks and bans. A timeout keeps its original end time. A moderator can clear a retained restriction after the member returns. These rules apply to departures after the upgrade.

In a [group direct message](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Messages-and-Uploads), a returning participant keeps a hard mute or hard deafen. Group administrators cannot set or clear their own hard mute or deafen, even after promotion.

If you report a refusal, include the action and the source and destination channels.

[Voice publication checks](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/media-plane/src/lib/roomManager.ts) · [Moderation checks](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/voice/mod_authority.go) · [Temporary grants](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/adr/0023-temporary-sbac-and-move-hierarchy-exception.md)

[Voice rank](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/rbac/voice_rank.go) · [Retained restrictions](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/migrations/000213_retain_voice_sanctions_across_membership.up.sql)

## Review inactive members in newer source builds

**Source builds.** These changes came after Desktop v0.6.3 and Self-Hosted v0.6.0. The newer Desktop fixes the **+ Add Role** menu inside the dialog and updates member status live. Moderators without **Manage Server** can use the new **Members** shortcut in the server menu. It requires **Assign Roles**, **Kick Members** or **View Member Activity**.

Search works from the first character and accepts names, handles and user IDs. Filter by role or status, or select a column heading to sort. Select a name or avatar to open a quick profile.

Activity dates need a compatible server. Pruning also requires continuous observation and an operator’s explicit approval for a single serving control plane. See [Member activity and pruning](https://github.com/Concord-Voice/Self-Hosted/wiki/Member-Activity-and-Pruning) for permissions, safe previews and interrupted confirmations.

[Desktop member management](https://github.com/Concord-Voice/Desktop/blob/7fbf8762581f31f30405200ae539c0ada0cb7a6a/docs/member-management.md)

## Check a refusal after a server upgrade

**Source builds after Self-Hosted v0.6.0** add these checks. They can affect older clients and integrations.

* **A role change fails.** Check category grants when assigning a role or syncing a channel. Removing or deleting a role can lift a denial. The server checks the access that would grant, and can require MFA enrollment for removal.
* **History or pins disappear.** Check **Read Message History** and the channel’s view permission together. The server also checks access when it delivers channel events and typing updates.
* **A timeout or ban fails.** Keep reasons to 512 characters or fewer. Use plain text. Timeouts accept whole seconds from 60 to 604800. The server saves a moderation change and its audit entry together.

[Role changes](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/rbac/role_conferral.go) · [Content access](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/rbac/channelperm/channelperm.go) · [Moderation rules](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/members/moderation_input.go)

## Custom server emoji for integrations

**Source builds after Self-Hosted v0.6.0** add a server API. Desktop v0.6.3 has no corresponding emoji management screen.

* Members can list a community’s emoji with `GET /api/v1/servers/{id}/emojis`. Self-Hosted has no tier limit on the number of emoji.
* Upload, rename and delete require **Manage Server**. Complete verification when the server requests it. Use a unique name of 2 to 32 lowercase letters, digits or underscores.
* Use a PNG, JPEG, WebP or GIF file up to 2 MiB. The server resizes it to fit 128 by 128 pixels. Processed output must fit 256 KiB for a still image or 512 KiB for animation.
* Reactions use `custom:<uuid>` in channels and direct messages. The sender must belong to the source community. Another community also requires **Use Other Server Emojis** there.

[Emoji API](https://github.com/Concord-Voice/Self-Hosted/tree/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/emojis) · [File limits](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/media/emoji.go) · [Reaction rules](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/messages/reactions.go)
