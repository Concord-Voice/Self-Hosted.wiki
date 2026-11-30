A community owner can change who speaks in a channel without logging in to the host. The Desktop app sends the change to the control plane. The control plane checks permissions for that community. An instance administrator uses a separate browser account to operate the host. [Admin Console](https://github.com/Concord-Voice/Self-Hosted/wiki/Admin-Console)

## Pick the right control in Desktop

Open the server's context menu and choose **Server Settings**. The sections you see depend on your permissions.

| Where | What you can change |
| --- | --- |
| **General → Server Info** | Edit the server name, icon and banner. Select **Save Changes** for the edited server settings. The control plane can read profile images when it processes them. |
| **General → Content Safety** | **Allow Embedded Content** controls link previews and embedded media for the community. With embeds enabled, moderators can still suppress an individual message's embeds. Save the changed setting. |
| **General → Invite Code** | An operator with invite permission can copy the active code or select **Generate Invite Code**. An invite generated here defaults to one use and expires in 24 hours. |
| **Roles** | Edit the permissions a role carries. This section requires the permission to manage roles. |
| **Members → Member List** | Assign a role to a person. This section requires the separate permission to assign roles. |
| A channel's context menu → **Channel Permissions** | Change the access rules for that channel. A category has its own **Category Permissions** menu item. |

If the server requires verification for administrative changes, complete the verification prompt before treating the change as saved. The app can also withhold a privileged action until you enroll a factor. Owning the physical host does not select the right account inside Desktop. [Server Settings page](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Servers/ServerSettingsPage.tsx) · [Server context menu](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Servers/ServerContextMenu.tsx)

## Give someone a role

1. In **Server Settings → Roles**, choose the role you want the person to hold.
2. Review its **Permissions**. If you edit the role, select **Save Role**. Everyone who already has that role also receives the change.
3. In **Server Settings → Members**, use **Search members** to find the person.
4. In their row, select **+ Add Role** and choose an assignable role.
5. To remove that assignment later, use the remove control on the person's role in the same row.

A role's position matters. The default role occupies the lowest position and stays with the community. The server enforces hierarchy when you edit or assign roles. If a role is missing from a member's menu, check the actor's permissions and role positions. Editing the role's permissions to fix one assignment changes access for everyone who holds it. [Role editor](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Servers/RoleEditorPanel.tsx) · [Member List](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Servers/MemberListPanel.tsx) · [Server role checks](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/rbac/handlers.go)

## Give one channel different rules

Open **Channel Permissions** from the channel's context menu. When **Sync with category permissions** is on, the parent category supplies the channel rules. The app locks the channel editor. Edit the category for a change that should reach all its synced channels. Turn off sync if the change applies to this channel alone.

For an independent channel, choose a role or a member as the override target. Select **Add Override** for a new rule. For an existing rule, choose it, edit the permissions and select **Save Override**. The editor offers the permissions that apply to the channel type.

Suppose two ordinary roles disagree about whether a member may speak. The server combines their base permissions, applies channel grants for roles, then applies channel denials for roles. A role denial wins at that stage. A member-specific grant comes next. A member-specific denial comes last. The resolver handles the owner and server Administrator separately. Testing with a regular member gives you a better picture of what that member can do. [Channel editor](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Channels/ChannelSettingsModal.tsx) · [Override editor](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/components/Permissions/OverridePanel.tsx) · [Permission resolver](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/rbac/resolver.go)

## Diagnose a voice moderation refusal

A moderator may have authority in one voice channel and lack it in the next. Start with their server role, then inspect overrides in the channel where the member is connected. Channel permissions can narrow the moderator's authority for that session. A channel grant alone cannot supply the required server moderation permission.

A move involves a second room. Check the moderator's access to both source and destination. A temporary destination grant for the moved member has its own lifetime. Persistent server mute and server deafen use server scope. A channel denial that blocks a session action does not clear a persistent server mute.

If you need to report a refusal, name the action, source channel and destination channel. [Voice moderation decision](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/adr/0023-temporary-sbac-and-move-hierarchy-exception.md) · [Control-plane checks](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/control-plane/internal/voice/mod_authority.go)
