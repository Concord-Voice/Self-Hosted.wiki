An invite gives someone access to a community on your instance. Give them the instance address separately. Desktop builds invite links with `invite.concordvoice.chat`. The link contains the code or custom name and omits your instance address.

These steps cover Desktop v0.6.3 with Self-Hosted v0.6.0. For missing permissions, see [Community permissions and moderation](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation).

Trying to add a friend? [Friend codes](https://github.com/Concord-Voice/Desktop/wiki/Friends-groups-and-invites#share-a-friend-code) and community invites do different jobs. For an invite, use Desktop. The [Mobile server list](https://github.com/Concord-Voice/Mobile/wiki/Home#where-are-my-servers-and-alerts) shows your existing communities.

## Invite one person

You need **Create Invite**. The two ways to create a code have different defaults.

| Where you create the code | Initial use limit | Expires after |
| --- | --- | --- |
| Right-click the server → **Invite to Server** | **No limit** | **1 day** |
| **Server Settings → General → Invite Code → Generate Invite Code** | 1 use | 24 hours |

1. Right-click the server and select **Invite to Server**.
2. Set **Max uses** to **1 use**. Choose a time under **Expires after**.
3. Select **Generate Invite Code**. If Desktop does not show **Copied!**, select **Copy**.
4. Send the code and the instance address privately to the intended member.

If **General → Invite Code** already shows a code, **Copy** reuses it. Check **Active Invites** in **Invite to Server** for its actual limits.

[Invite options](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Servers/InviteToServerModal.tsx) · [General settings](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Servers/ServerSettingsPage.tsx) · [Server defaults](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/invites/handlers.go)

## Join the right community

1. [Sign in to the intended instance](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In).
2. Select **Add Server → Join a Server**.
3. In **Invite Code or Custom Link**, enter only the code or custom name. For a link ending in `/my-club`, enter `my-club`. Preserve uppercase and lowercase letters in a standard code.
4. Check the community name and icon in the preview. If either is unexpected, stop and confirm the instance with the sender.
5. Select **Join Server**. Desktop confirms the community name when you join.

If a link opens the join window, check the same preview before you join. If a code fails, check the selected instance first. Ask for a new code if the old one expired, reached its use limit or the sender revoked it.

**If a member joined but cannot see a channel**, check the member’s [channel permissions](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation#give-one-channel-different-rules). Joining requests encryption keys only for channels the new member can view. For a voice channel’s chat, check **View Voice Channels** on the parent room.

**Integrations on source builds after Self-Hosted v0.6.0** must use an accepted invite. The server removed direct member creation through `POST /api/v1/servers/{id}/members`. After directory access checks, a revoked, expired or exhausted invite returns `valid: false` without community details. Check that field even when the request returns HTTP 200.

[Invite API changes](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/invites/handlers.go) · [Invite links](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/utils/messaging/inviteUrl.ts) · [Join window](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Servers/JoinServerModal.tsx)

## Set a reusable custom link

Self-Hosted includes custom links. A member with **Manage Server** can set one alongside ordinary codes.

1. Open **Server Settings → General → Custom Invite Link**.
2. In **Invite URL**, use 3 to 32 characters. Use lowercase letters, numbers or single hyphens. Start and end with a letter or number.
3. Select **Save Custom Link**. Complete verification if prompted.
4. Wait for the confirmation message. Select **Copy Link**.

You can change the name once every 24 hours. If editing is unavailable, check the displayed time. **Remove Custom Link** works during the waiting period. After a change or removal, other communities cannot claim the old name for seven days. If you cannot find the section, check that your server advertises custom invites.

[Custom link editor](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Servers/VanityInviteEditor.tsx) · [Custom invite rules](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/invites/vanity.go)

## List a community in Airspace

Airspace lets signed-in users search the directory on the connected instance. Listing the community creates a permanent directory invite. Review the default `@all` permissions before you list it. Leave **List in Airspace** off for an invitation-only community.

1. With **Manage Server**, open **Server Settings → Airspace**.
2. Turn on **List in Airspace**. Enter a description, select two to five **Topic Tags** and choose the primary language.
3. Set **Adults Only (18+)** and **NSFW Server** as appropriate. If at least one-third of channels are NSFW, the server locks **NSFW Server** on. Linked voice chats do not count as separate channels.
4. Review **Live Airspace Card Preview**. Select **Save Directory Settings** and complete any verification.
5. After Desktop confirms the change, check the **Permanent Directory Invite**.

To replace a directory code, select **Rotate Invite** and confirm. The old directory code stops working immediately. Existing members keep access. To withdraw the listing and revoke its directory invite, turn off **List in Airspace** and save.

Members can select **Add Server → Explore Airspace**. If a filtered batch is empty, select **Load more** when available. Otherwise, try **Clear filters**. Desktop hides Airspace when the instance reports no directory support.

[Directory settings](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Servers/ServerDirectorySection.tsx) · [Search results](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Airspace/AirspacePage.tsx) · [Directory invites](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/directory/manage.go) · [Server capabilities](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/servercapabilities/handlers.go)

## Resolve a directory refusal

**The listing will not save.** Keep the description within 240 characters. Add up to four distinct **Search Keywords**, each 2 to 45 characters long. The server checks the description, keywords, community name and badge for prohibited content or impersonation. It checks later name and badge changes too.

**The server has been delisted.** Check the reason in **Airspace**. Only an instance administrator can lift a moderation restriction. Reinstatement lets a manager list the community again. It does not republish the listing automatically.

**An eligible member cannot see an NSFW community.** **Adults Only (18+)** describes the community. **NSFW Server** restricts discovery and directory invitations. The member needs age verification and **Allow NSFW content** in **Settings → Account → NSFW Content Access**. Then select **Show NSFW servers** in Airspace.

**A member joined but cannot open a restricted room.** The channel has its own **NSFW (18+)** setting under **Edit Channel**. A voice channel passes that setting to its chat. The server checks eligibility for messages, reactions, pins, attachments and voice joins.

[Listing checks](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/directory/validate.go) · [Directory moderation](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/directory/admin.go) · [Channel rules](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/channels/nsfw_ratio.go) · [Account controls](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Settings/NsfwContentGate.tsx)

## Decide which links show previews

For individual choices, see [Desktop link previews](https://github.com/Concord-Voice/Desktop/wiki/Link-previews). For a community, check the server rule first.

**For a community**, open **Server Settings → General → Content Safety** with **Manage Server**. Set **Allow Embedded Content**, then select **Save Changes**. The server applies this setting when it receives each message. Test a new message with a public HTTPS link. Changing the setting cannot restore previews on older suppressed messages.

A moderator with **Manage All Messages** can suppress embeds on an individual message. A personal setting cannot reverse that decision.

**For your own account**, open **Settings → Privacy → Privacy Controls → Content Safety → Embedded Links**. Your device contacts preview sites directly. They can see your IP address even for an encrypted message.

| Mode | What Desktop loads automatically |
| --- | --- |
| **Deny All** (default) | No external previews. Select **Preview link** for a single allowed message. |
| **Allow Exceptions** | Only links from **Trusted Domains**. |
| **Deny Exceptions** | Eligible links except those from **Blocked Domains**. |
| **Allow All** | All eligible public HTTPS links, subject to message restrictions. |

For an exception, enter a domain such as `example.com` and select **Add**. The entry covers subdomains. **Trust all links from …** changes your saved rules. Use **Preview link** for a one-time decision.

* **No preview appears.** Check that Desktop decrypted the message. Check whether the server allowed embeds when the sender posted it. A media preview can also depend on a second domain that your rules block.
* **Two devices disagree.** Desktop pauses automatic previews while it checks the saved policy. If a conflict appears, select **Compare settings**. Choose **Re-apply draft** to use the local change or **Discard** to keep the account setting. Older servers without sync keep the choice on that device.
* **An older app cannot change your password.** The server keeps encrypted preview rules separate from ordinary preferences. After you save these rules, change your password in a [compatible app](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Updates) that can update both records.
* **A GIF still loads.** GIFs from the KLIPY picker use the instance proxy. Turn off **Load GIFs from KLIPY automatically** under **Content Safety** for a **Click to load** prompt.

[Password changes](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/users/handlers.go) · [Privacy settings and rich media](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/docs/privacy-settings.md) · [Preview controls](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Settings/EmbeddedLinksPolicyControls.tsx) · [Message rules](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/messages/handlers.go) · [GIF controls](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Chat/GifEmbed.tsx)
