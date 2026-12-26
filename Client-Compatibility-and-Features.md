Start with the **server address**, **server release** and **app version**. Two people can use the same Desktop build and see different options on different instances.

## Check your version pair

These examples use [Self-Hosted v0.6.0](https://github.com/Concord-Voice/Self-Hosted/releases/tag/v0.6.0) and [Desktop v0.6.3](https://github.com/Concord-Voice/Desktop/releases/tag/v0.6.3).

| Question | What to expect |
| --- | --- |
| Can everyone send encrypted messages? | Desktop versions before 0.4.4 cannot send channel or conversation keys on this server. [Check installed versions](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Updates) before the server upgrade. |
| Why is there no passkey sign-in or backup email option? | The client has these controls. The server support arrived [after v0.6.0](https://github.com/Concord-Voice/Self-Hosted/pull/839). A security key used as a second factor is a separate option. [Sign-in guide](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In) |
| Can a group DM include 25 people? | The v0.6.0 limit is 10, including the creator. Check [group size and uploads](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Messages-and-Uploads). |
| Can people list a community or choose a custom invite? | Check the directory and invite flags below, then the member’s [permissions and server settings](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Invites-and-Link-Previews). |
| Why is a call missing from DM history while it is live? | This server release lacks [live DM call events](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Voice-and-Screen-Sharing#a-dm-shows-the-result-only-after-the-call-ends). Check audio separately. |
| Where is the inactive-member preview? | It requires newer [Desktop](https://github.com/Concord-Voice/Desktop/pull/569) and [server](https://github.com/Concord-Voice/Self-Hosted/pull/863) changes. Check [activity dates and pruning permissions](https://github.com/Concord-Voice/Self-Hosted/wiki/Member-Activity-and-Pruning). |

## Read what this instance advertises

Use the API hostname with a certificate your machine trusts. Replace `api.example.org` with your own host. These are public, read-only requests. Neither endpoint needs an account token.

```sh
curl --fail --silent --show-error https://api.example.org/api/v1/client/config
curl --fail --silent --show-error https://api.example.org/api/v1/server/capabilities
```

In [client configuration](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/clientconfig/handlers.go), compare `mediaPlaneUrl`, `turn.host` and `turn.realm` with the [voice setup](https://github.com/Concord-Voice/Self-Hosted/wiki/Voice-and-TURN-Checks). Also check `minVersion` and `featureFlags.gifsEnabled`.

The capabilities response describes the server type, sign-in methods and available features. Expect `server.instanceType` to read `self-hosted`. If the server reports `dev` for its version, check the actual build identity. That field defaults to `dev` when the operator has not set `SERVER_VERSION`.

| What the user wants | What a self-hosted instance supplies | What the operator checks |
| --- | --- | --- |
| Register with email and password | Password registration requires email verification. | Register a test account and complete verification through your SMTP service. |
| Add multifactor authentication | TOTP and configured security keys appear in `auth.mfaMethods`. Phone delivery is optional. | Check [`auth.phoneMfa`](https://github.com/Concord-Voice/Self-Hosted/wiki/Phone-Verification) separately, then account eligibility and the [sign-in settings](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In). |
| Use an enterprise or social login | Google and Apple sign-in are disabled by self-hosted policy. The descriptor also reports LDAP and SAML unavailable. | Offer the supported sign-in methods for this instance. |
| Use premium community features | The server grants the current self-hosted entitlement set. | Look for `features.entitlementMode` equal to `self-hosted-unlocked`. User roles still control what members may do. |
| Upload a large attachment | The instance can set its own per-file limit. | Check `customizedSettings` for `attachmentMaxBytes` and `features.chunkedAttachmentUpload` for large transfers. |
| Find a community or use a custom link | The server advertises options separately. | Check `features.airspaceSupported`, `features.vanityInvitesSupported` and `features.serverTagsSupported`. Older servers can omit them. |
| Sync link preview preferences | The server can store a separate encrypted preview policy. | Check `features.linkPreviewPolicySync`. If discovery fails, Desktop suppresses automatic previews. |
| Opt in to Activity History | Eligibility depends on the cluster gate, one explicitly configured replica and the operator's disclosure. Each user makes their own consent choice. | Check for `features.activityHistorySupported` and review the operator name and HTTPS privacy-policy URL. |
| Use the GIF picker | The optional provider integration needs a configured Klipy key. | Check the configuration and the user-facing picker. A self-hosted entitlement does not create a provider account. |

Community permissions, client support and instance capabilities are separate checks. For example, an instance can support voice while a member lacks permission to join a particular channel. [Community permissions and moderation](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation)

Self-hosted communities do not need a subscription or boost purchase to unlock these features. Hosted billing and the Pilot update channel are separate services.

### On servers built after v0.6.0

Compare the deployed commit with the [server release guide](https://github.com/Concord-Voice/Self-Hosted/wiki/Server-Release-Guide). The [newer response](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/servercapabilities/handlers.go) adds these checks.

* `auth.passkeysSupported` reflects a configured WebAuthn relying party ID. Test the actual hostname and origin before relying on a passkey.
* `auth.mfaRequiredAtSignup`, `auth.termsUrl` and `auth.privacyPolicyUrl` describe the [signup requirements and policy links](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets#settings-added-after-v060).
* `features.memberManagement` equal to 1 indicates support for additional member data. Check the moderator’s permissions and the separate pruning switch before attempting a removal.

For a custom client, check the [version declaration and WebSocket ticket](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-and-API-Integration) on each connection.

## Handle a client-version refusal

Self-Hosted v0.6.0 checks for Desktop 0.4.4 or later when a client sends encryption keys. This check applies even if the operator leaves `CLIENT_MIN_VERSION` unset. [Release upgrade notes](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-quickstart.md)

The server also supports minimum reader versions for Desktop, iOS and Android. It checks the declared client version on authenticated HTTP and WebSocket paths. Public setup and recovery routes remain reachable. Successful capability discovery alone does not establish compatibility for a signed-in user.

1. Record the client platform and version from the affected installation.
2. Check whether the server returned `CLIENT_VERSION_TOO_OLD` on the authenticated request.
3. Compare the installed version to the configured floor. Use `CLIENT_MIN_VERSION` for Desktop, `CLIENT_MIN_VERSION_IOS` for iOS and `CLIENT_MIN_VERSION_ANDROID` for Android.
4. [Update Desktop](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Updates) or [check your Mobile build](https://github.com/Concord-Voice/Mobile/wiki/Check-a-mobile-build).
5. Send a new message and a small attachment from Desktop.
6. Open both on the affected device.
7. If only one account or channel still fails, inspect membership and permissions before changing a deployment-wide setting.

A client version declaration expresses compatibility. It does not identify the user or grant a permission. Keep a known-good client available when rehearsing upgrades. [Capability and version contract](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/api/server-capabilities.md) · [Verify and update a release](https://github.com/Concord-Voice/Self-Hosted/wiki/Verify-and-Update-a-Release)

## Two Desktop installations look different

First compare **App Version** and the selected instance. Then check each person’s settings.

* Under **Settings → Appearance → Theme**, **Background atmosphere** adds grain and a slow glow. **Reduce Animations** stops the motion. **High Contrast** hides both effects. Select **Apply** to keep a change or **Revert** to discard it.
* If a preference differs after a connection failure, reconnect with the same account. Desktop retries failed uploads a limited number of times. Check the setting again on the second device.
* For a link preview conflict, [compare the saved rules](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Invites-and-Link-Previews) before you overwrite either copy.

[Appearance controls](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Settings/AppearanceSection.tsx) · [Preference sync](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/services/system/preferencesSync.ts)

## Desktop works but Mobile cannot connect

Check the [Mobile build](https://github.com/Concord-Voice/Mobile/wiki/Home) first. These notes cover [Mobile source at 8f8a7e1](https://github.com/Concord-Voice/Mobile/tree/8f8a7e10c72c06963b0499a642a9f26bf7f0f1bb).

| Where it stops | What to check |
| --- | --- |
| **Server** | Enter the API address, such as `https://api.example.org`. Leave out `/api/v1`. Check that the phone trusts the certificate. |
| **Create account** | Self-Hosted v0.6.0 and newer source have different [registration requirements](https://github.com/Concord-Voice/Mobile/wiki/Sign-in-and-saved-sessions#create-an-account). See the consent check below. |
| **Two-step check** | Mobile accepts authenticator, email and backup codes when available. For a passkey or a separate phone step, [use Desktop](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In). |
| The first request after sign-in | Compare the platform version with the [minimum for that platform](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features#handle-a-client-version-refusal). |
| The list opens but a chat disconnects | Check the connection origin below. Then [reopen the conversation](https://github.com/Concord-Voice/Mobile/wiki/Connection-and-sign-in-errors). |

**Older accounts on Mobile.** If members see **Upgrade to Argon2id**, ask them to keep using their password. On v0.6.0 and source `266475e`, accepting that change can remove their stored copies of channel and DM keys. See the [Mobile history warning](https://github.com/Concord-Voice/Mobile/wiki/Account-access-and-recovery#before-you-upgrade-a-key-format).

### Register from a phone

[Self-Hosted at 266475e](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/auth/handlers.go#L626-L638) requires separate acceptance of the Terms of Service and Privacy Policy. The [Mobile form](https://github.com/Concord-Voice/Mobile/blob/8f8a7e10c72c06963b0499a642a9f26bf7f0f1bb/src/core/ConcordApi.ts#L1065-L1083) omits both fields. [Register in Desktop](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In#create-an-account-on-this-instance) on the same service. Then [sign in on Mobile](https://github.com/Concord-Voice/Mobile/wiki/Sign-in-and-saved-sessions).

### Check the WebSocket connection

The mobile WebSocket uses the fixed application origin `app://concord-mobile`. The production Compose configuration includes that origin in `ALLOWED_ORIGINS`. Preserve it when reviewing custom ingress settings. The origin header is a protocol setting. The user enters the server's HTTPS address in the client.

A phone can receive a [direct message](https://github.com/Concord-Voice/Mobile/wiki/Friends-and-direct-messages) without supporting channel chat or calls. Use [Desktop for the call test](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Voice-and-Screen-Sharing). [Mobile socket](https://github.com/Concord-Voice/Mobile/blob/main/src/core/socket.ts) · [Mobile design](https://github.com/Concord-Voice/Mobile/blob/main/docs/architecture.md)
