Use Desktop to change who can join a channel, speak or manage a community. The [Admin Console](https://github.com/Concord-Voice/Self-Hosted/wiki/Admin-Console) uses a separate account for instance administration.

These steps cover Desktop v0.6.3 with Self-Hosted v0.6.0. The last section describes later source changes.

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

The default role stays with every member. Desktop omits it and roles the person already has from the menu. The server checks role rank on assignment. If the menu opens but the change fails, check your permissions and rank before editing the role itself.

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

**Two roles disagree.** The server combines base roles, then applies role grants followed by role denials for the channel. A role denial wins at that stage. Member grants come next and member denials come last.

[Channel editor](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Channels/ChannelSettingsModal.tsx) · [Override controls](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Permissions/OverridePanel.tsx) · [Channel management](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/utils/policy/channelManagement.ts) · [Permission sets](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/rbac/types.go) · [Resolver](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/rbac/resolver.go)

## Diagnose a voice moderation refusal

For a member who cannot publish, check **View Voice Channels** and **Join Voice** first. Self-Hosted v0.6.0 requires both **Video** and **Screen Share** for camera or screen video. Microphone and shared sound require **Speak**. See [Desktop voice and screen sharing](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Voice-and-Screen-Sharing).

For a moderator, start with their server role. Check overrides in the member’s current voice channel. Channel rules can restrict a session action. A channel grant alone cannot supply the required server moderation permission.

For a move, check the moderator's access to both rooms. A temporary grant for the moved member expires separately. Persistent server mute and deafen apply across the server. A channel denial does not clear a persistent mute.

If you report a refusal, include the action and the source and destination channels.

[Voice publication checks](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/media-plane/src/lib/roomManager.ts) · [Moderation checks](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/voice/mod_authority.go) · [Temporary grants](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/adr/0023-temporary-sbac-and-move-hierarchy-exception.md)

## Review inactive members in newer source builds

**Version limit.** These changes came after Desktop v0.6.3 and Self-Hosted v0.6.0. The newer Desktop fixes the **+ Add Role** menu inside the dialog and updates member status live. Moderators without **Manage Server** can use the new **Members** shortcut in the server menu. It requires **Assign Roles**, **Kick Members** or **View Member Activity**.

Search works from the first character and accepts names, handles and user IDs. Filter by role or status, or select a column heading to sort. Select a name or avatar to open a quick profile.

The server must report support for member management. **View Member Activity** grants access to two dates across the community.

**Last Server Activity** records a message sent in a server channel or a successful server voice join. **Last visibly online** records public Online or Do Not Disturb presence. Invisible members can still be active. An unknown date gives no evidence of inactivity.

Pruning also requires **Kick Members** and sufficient activity records for the selected period.

1. Open **Members → Prune members…**. Choose the activity measure and an available period.
2. Select **Preview members**. The preview changes no memberships. It shows up to 25 candidates and expires after five minutes.
3. Check the cutoff and names. Select only the people you intend to remove.
4. Check the count on the removal button before you confirm. The server checks each selection again and protects members currently in server voice.
5. Read the result for each member. If confirmation stops, select **Check status** before taking another action.

If the preview remains unconfirmed, review and select the members again. If it expires, create a new preview. Removal ends membership only. It keeps messages, files and accounts and imposes no ban.

[Desktop member management](https://github.com/Concord-Voice/Desktop/blob/7fbf8762581f31f30405200ae539c0ada0cb7a6a/docs/member-management.md) · [Server permissions and preview checks](https://github.com/Concord-Voice/Self-Hosted/blob/dbd42125e20d0461da99e7dca87bf0d3c1d49fb3/docs/api/member-management.md)
