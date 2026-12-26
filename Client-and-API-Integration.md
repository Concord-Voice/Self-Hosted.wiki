Use this checklist if you maintain a client, reverse proxy or integration. For app instructions, start with [Desktop sign-in](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In) or [Mobile sign-in](https://github.com/Concord-Voice/Mobile/wiki/Sign-in-and-saved-sessions). These steps describe Self-Hosted v0.6.0 unless a row says otherwise.

## Check the API address

1. Use the HTTPS API origin for the selected instance. Send no credentials for the two [public discovery requests](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features#read-what-this-instance-advertises).
2. Confirm that `/api/v1/client/config` returns application configuration and `/api/v1/server/capabilities` describes the intended instance. An HTML sign-in page indicates an ingress problem.
3. Check each feature separately. An omitted capability on an older server differs from a failed request. Retry a failed discovery before changing account settings.
4. Use a dedicated test account. Verify email and complete the sign-in checks that the instance requests.

Use the [v0.6.0 API specification](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/api/openapi.yaml) for this release. An account session belongs to its instance. Keep cached account data and pending registration state separate for each connection.

## Open the messaging connection

1. Declare the actual client version as `X.Y.Z` without a leading `v`. Use `X-Concord-Client-Version` for HTTP and `client_version` for the WebSocket connection.
2. Request a single-use ticket with the authenticated `POST /api/v1/auth/ws-ticket` endpoint.
3. Use the ticket immediately for the secure WebSocket upgrade at `/api/v1/ws`. Pass it in the `ticket` query parameter. Keep query strings out of logs. The ticket expires within 30 seconds.
4. On reconnect, request a fresh ticket. Confirm that the proxy forwards the upgrade and that the client receives events for an authorized channel.

For Mobile, send `ios` or `android` in the HTTP header `X-Concord-Client-Platform` and the WebSocket parameter `client_platform`. If you omit the platform, the server applies the Desktop minimum version. An unknown platform returns HTTP 400. See the [Mobile connection code](https://github.com/Concord-Voice/Mobile/blob/8f8a7e10c72c06963b0499a642a9f26bf7f0f1bb/src/core/ConcordApi.ts#L462-L474).

The messaging socket and media signaling use different connections. If chat succeeds but voice fails, use [voice and TURN checks](https://github.com/Concord-Voice/Self-Hosted/wiki/Voice-and-TURN-Checks).

[Version fields](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/api/server-capabilities.md#compatibility-declaration-and-reader-floor) · [Ticket lifetime](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/auth/ws_ticket.go) · [Connection contract](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/api/README.md#websocket)

## Identify a failed request

| Result | Next check |
| --- | --- |
| HTTP 400, `wrapped_key_versions_invalid` | On requests that send wrapped keys, supply one positive version for each recipient. The two recipient sets must match exactly. |
| HTTP 403, `CLIENT_VERSION_TOO_OLD` | Check the minimum version and the [Desktop 0.4.4 requirement](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features#handle-a-client-version-refusal) for sending keys. |
| HTTP 409, `stale_recipients` during group key rotation | Refresh membership and recipient key versions before attempting the rotation again. An older request can already be out of date. |
| HTTP 507 or a WebSocket error with `message_storage_capacity` | Ask the operator to check [message ID limits](https://github.com/Concord-Voice/Self-Hosted/wiki/Message-Capacity). Deleting messages cannot free these reservations. |
| HTTP 429 | Pause retries. Honor `Retry-After` when present. Compare the failing route with simultaneous requests from other clients on the same network. |
| Group members see different messages or voice rosters | Compare channel visibility, history permission and current membership. A connected socket alone grants no access to a specific channel. |

For a voice roster, clients can request `voice_roster_v2=1` at connection time. Apply the initial snapshot before later changes. Check that the roster matches the member’s visible channels. [Key delivery contract](https://github.com/Concord-Voice/Self-Hosted/pull/704) · [Voice lifecycle](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/architecture.md) · [Permissions](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation)

## Check integrations against newer source

These changes follow v0.6.0. Match your deployed revision before using them to explain an error.

| Area | What to test |
| --- | --- |
| [Account creation](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/auth/handlers.go#L626-L638) | Collect separate consent for the terms and privacy policy. Send `terms_accepted` and `privacy_accepted` with the age confirmation. Check the [Mobile registration limit](https://github.com/Concord-Voice/Mobile/wiki/Sign-in-and-saved-sessions#create-an-account). |
| [Messaging authentication](https://github.com/Concord-Voice/Self-Hosted/pull/853) | A reusable access token in the WebSocket URL no longer works. Use the ticket flow above. |
| [Browser requests](https://github.com/Concord-Voice/Self-Hosted/pull/851) | The updated nginx configuration counts preflight requests separately. An nginx rate limit returns 429 with a retry delay. A successful preflight alone does not authorize the following request. |
| [Server identifiers](https://github.com/Concord-Voice/Self-Hosted/pull/814) and [inline images](https://github.com/Concord-Voice/Self-Hosted/pull/813) | Use the server UUID as returned. For inline icons or banners, confirm that the server can read the dimensions. Keep each side within 10,000 pixels and the total within 50 megapixels. |
| [Cached images](https://github.com/Concord-Voice/Self-Hosted/pull/844) | For supported images, retain the opaque ETag with the authorized user’s cached copy. A 304 means reuse that copy. Refresh a group DM icon on `dm_conversation_updated`. |
| [Conversation events](https://github.com/Concord-Voice/Self-Hosted/pull/833) and [pinned files](https://github.com/Concord-Voice/Self-Hosted/pull/376) | Check DM call updates. Verify that pinned DMs include their attachments. |
| [Membership](https://github.com/Concord-Voice/Self-Hosted/pull/852) and [visibility](https://github.com/Concord-Voice/Self-Hosted/pull/854) | Use the [invite flow](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Invites-and-Link-Previews) to join a community. After an access change, verify content, typing and live events with an ordinary member account. |
| [Friend requests](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docs/api/openapi.yaml#L9683-L9745) | For HTTP 409, refresh your list. Check for an existing friendship or a pending request in either direction. |
| [Personal notes](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docs/api/openapi.yaml#L5911-L5937) | Expect 201 for a new conversation and 200 for an existing one. Simultaneous requests should return the same conversation. |

For support, record the server release, client build, request method, route template, status and error code. Exclude headers, private identifiers, query strings, message contents and credentials. [Data retention](https://github.com/Concord-Voice/Self-Hosted/wiki/Data-Retention)
