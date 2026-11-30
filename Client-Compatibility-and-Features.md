If two people connect to different instances, they can see different sign-in options with the same client build. Start at the server each person selected.

## Read what this instance advertises

Use the API hostname with a certificate your machine trusts. Replace `api.example.org` with your own host. These are public, read-only requests. Neither endpoint needs an account token.

```sh
curl --fail --silent --show-error https://api.example.org/api/v1/client/config
curl --fail --silent --show-error https://api.example.org/api/v1/server/capabilities
```

The first endpoint supplies runtime client configuration. The second describes the server type, sign-in methods and available features. Expect `server.instanceType` to read `self-hosted`. If the server reports `dev` for its version, check the actual build identity. That field defaults to `dev` when the operator has not set `SERVER_VERSION`.

| What the user wants | What a self-hosted instance supplies | What the operator checks |
| --- | --- | --- |
| Register with email and password | Password registration requires email verification. | Register a test account and complete verification through your SMTP service. |
| Add multifactor authentication | The descriptor advertises TOTP. It lists WebAuthn when the relying party is configured. | Check `auth.mfaMethods` and the relying-party domain and origins. |
| Use an enterprise or social login | Google and Apple sign-in are disabled by self-hosted policy. The descriptor also reports LDAP and SAML unavailable. | Offer the supported sign-in methods for this instance. |
| Use premium community features | The server grants the current self-hosted entitlement set. | Look for `features.entitlementMode` equal to `self-hosted-unlocked`. User roles still control what members may do. |
| Upload a large attachment | Chunked upload requires the associated storage and session routes. | Inspect `features.chunkedAttachmentUpload` and test an upload and readback. Older servers can omit the flag. |
| Opt in to Activity History | Eligibility depends on the cluster gate, one explicitly configured replica and the operator's disclosure. Each user makes their own consent choice. | Check for `features.activityHistorySupported` and review the operator name and HTTPS privacy-policy URL. |
| Use the GIF picker | The optional provider integration needs a configured Klipy key. | Check the configuration and the user-facing picker. A self-hosted entitlement does not create a provider account. |

Community permissions, client support and instance capabilities are separate checks. For example, an instance can support voice while a member lacks permission to join a particular channel. [Community permissions and moderation](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation)

## Handle a client-version refusal

The source supports minimum reader versions for Desktop, iOS and Android. It checks the declared client version on authenticated HTTP and WebSocket paths. Public setup and recovery routes remain reachable. Successful capability discovery alone does not establish compatibility for a signed-in user.

1. Record the client platform and version from the affected installation.
2. Check whether the server returned `CLIENT_VERSION_TOO_OLD` on the authenticated request.
3. Compare the installed version to the configured floor. `CLIENT_MIN_VERSION` applies to Desktop. iOS and Android have separate settings.
4. Update the client to a build suitable for this server. Repeat sign-in, message retrieval and attachment readback.
5. If only one account or channel still fails, inspect membership and permissions before changing a deployment-wide setting.

A client version declaration expresses compatibility. It does not identify the user or grant a permission. Keep a known-good client available when rehearsing upgrades. [Capability and version contract](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/api/server-capabilities.md) · [Verify and update a release](https://github.com/Concord-Voice/Self-Hosted/wiki/Verify-and-Update-a-Release)

## Desktop works but Mobile cannot connect

Test the same HTTPS origin from both devices. Use a hostname and certificate chain that the phone trusts. Check the iOS or Android reader floor, even if the Desktop floor accepts the installed desktop build.

The mobile WebSocket uses the fixed application origin `app://concord-mobile`. The production Compose configuration includes that origin in `ALLOWED_ORIGINS`. Preserve it when reviewing custom ingress settings. The origin header is a protocol setting. The user enters the server's HTTPS address in the client.

A successful Desktop sign-in does not verify mobile connectivity or the mobile feature set. Compare the server's declared capabilities with the client build's supported authentication and identity formats. [Mobile socket](https://github.com/Concord-Voice/Mobile/blob/main/src/core/socket.ts) · [Mobile design](https://github.com/Concord-Voice/Mobile/blob/main/docs/architecture.md)
