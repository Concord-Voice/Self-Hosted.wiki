A text message and a voice call take different paths through your host. That matters when chat works but nobody can hear you.

## Send a message

1. The sender's device encrypts the message for the conversation.
2. The client sends the encrypted envelope over its message connection. Host nginx forwards the WebSocket connection to the Go control plane on loopback.
3. The control plane checks membership, send permission and the key version. PostgreSQL stores the ciphertext and routing metadata.
4. The WebSocket hub notifies eligible connected clients. Each recipient's device uses its own keys to read the message.

The hub keeps live connections and channel subscriptions in memory. One control-plane process handles the self-hosted stack. Redis supports short-lived state such as presence and authorization checks. Restarting that process interrupts live connections. Persisted messages remain in PostgreSQL. [Control-plane implementation](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal)

### What happens on reconnect?

The client requests a single-use ticket with `POST /api/v1/auth/ws-ticket` and uses it within 30 seconds to open `/api/v1/ws`. Each reconnect needs a fresh ticket. Check [client and API integration](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-and-API-Integration) when sign-in works but live messages stop.

In the [Mobile pre-alpha](https://github.com/Concord-Voice/Mobile/wiki/How-it-works), the conversation list and an open chat use separate connections. You can receive a friend request while a chat says **Disconnected**. Reopen the [affected conversation](https://github.com/Concord-Voice/Mobile/wiki/Connection-and-sign-in-errors) to reconnect.

Self-Hosted v0.6.0 uses separate database roles. A short-lived job applies migrations as the owner. The running control plane uses an application role. Back up the [owner files](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets#credentials-the-installer-generates) with your recovery materials.

### What remains after deletion?

The database keeps a reservation for each message ID so another message cannot reuse it. A reservation contains only the ID. [Message capacity](https://github.com/Concord-Voice/Self-Hosted/wiki/Message-Capacity) explains how to check the limit. [Data retention](https://github.com/Concord-Voice/Self-Hosted/wiki/Data-Retention) covers message timers, queued account deletion, stored objects and backup copies.

## Add an attachment

The sender encrypts a private attachment before upload. The control plane handles authorization and object storage. Other participants fetch the encrypted object and decrypt it on their devices. Avatars and banners follow a separate path. The server can read those images, along with account details, channel membership and message metadata.

The same client action can use bundled MinIO or your external bucket. That choice changes who needs to back up the objects. [Storage](https://github.com/Concord-Voice/Self-Hosted/wiki/Storage)

## Join a voice channel

The control plane checks channel access. The client then uses Socket.IO to negotiate a WebRTC transport with the media plane. Its mediasoup workers forward encrypted audio, video and screen-share frames to other call participants. Recipients decrypt them on their devices.

Clients try the advertised media address. If the network blocks a direct path, the client can use short-lived credentials for the coturn relay. NATS carries service events and JetStream carries durable voice commands. Call audio travels over WebRTC. Verify the [direct and relayed paths](https://github.com/Concord-Voice/Self-Hosted/wiki/Voice-and-TURN-Checks) separately.

If two people can chat but a call fails, start with the announced IPv4 address and media ports. Test a relayed call from a separate network. A working API proves little about the path your audio took. [Planning your server](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server)

### Why is someone still in the roster after the call drops?

On Self-Hosted v0.6.0, the media plane closes the broken connection immediately. The control plane [holds the person’s place for up to 60 seconds](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/architecture.md#L127). Returning to the same channel during that time can reclaim the slot. Joining another channel, a moderator’s action or a dismissal can end the wait early.

A name in the roster tells you little about the audio. Check the [call on both devices](https://github.com/Concord-Voice/Desktop/wiki/Calls-and-screen-sharing).

## What your users see

Clients read `GET /api/v1/server/capabilities` to discover the deployment type, authentication choices and available features. Self-hosted users receive the service's self-hosted entitlement set. That does not configure optional integrations for you. Password sign-in is available. Self-hosted policy disables Google and Apple sign-in. [Activity History](https://github.com/Concord-Voice/Self-Hosted/wiki/Data-Retention#distinguish-activity-history-from-moderation-records) requires operator configuration and user consent. [Capability contract](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/api/server-capabilities.md)

Server owners [manage their communities](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation) through the client. An instance administrator can enable a separate Admin Console. Host operations through the optional Host Agent require separate enrollment and authorization. Keep the console and agent setup with the people responsible for the host. [Host Agent guide](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-host-agent.md)

For service boundaries and source paths, see the [Self-Hosted architecture](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/architecture.md).

## What Desktop gets from your server

Desktop v0.6.3 uses the [interface bundled with the app](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/main/spaLoader.ts) on self-hosted connections. Your instance supplies the service configuration and available features. [Updating Desktop](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Updates) changes what the client understands. The server still controls which features it offers.

For example, a member can see a different [attachment limit](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Messages-and-Uploads) after connecting to another instance. The member’s role controls access to each channel. A [screen share](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Voice-and-Screen-Sharing) also depends on the operating system and capture permissions.

## Where the state lives

| If this service restarts | What survives or needs to reconnect |
| --- | --- |
| Desktop | [Unsent drafts](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery#where-unsent-drafts-went) belong to the device. A server backup cannot restore them. |
| Control plane | PostgreSQL retains accounts and messages. Connected clients must rebuild their WebSocket subscriptions. The hub belongs to one control-plane process. |
| Media plane | Active WebRTC transports belong to the worker processes. Clients need a new media connection after the service loses a transport. |
| PostgreSQL | Its named volume contains durable account, membership, key and message records. The logging and application containers do not replace this volume. |
| Redis | Short-lived tickets, presence, budgets and active authorization data live here. The application backup covers a different set of data. |
| NATS | JetStream keeps selected commands in the broker's own volume. It carries instructions and events between services. |
| Object storage | The database references files by their storage records. Back up the bundled objects or preserve a matching external bucket recovery point. |

The API can approve a call even though the remote participant's media packets never reach the host. Likewise, ciphertext can exist in PostgreSQL while an authorized device still lacks the key to read it. Separate connection, access, storage and decryption checks when triaging a report.

## What changes when a member leaves?

The control plane tracks membership and determines who should receive the next channel key version. A device with the channel key material wraps the new key for each eligible recipient. The server stores and distributes those wrapped copies. A removed recipient may still have an older key or plaintext from an earlier conversation.

For calls, the server checks the channel and the participant's permission to join. The media plane enforces permitted membership and forwards packets. Each device encrypts its media frames. DTLS-SRTP also protects the WebRTC transport. With a compatible layered video stream, the media plane can select a layer without opening the encrypted content. [Message and media architecture](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/architecture.md) · [Encrypted video layers](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/adr/0022-simulcast-under-e2ee.md)

## How the server handles account keys

In the [current password flow](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docs/architecture.md#privacy-and-trust), the control plane receives the password over TLS. A member still relies on the running service for sign-in and recipient key lookup. The optional [account-key authority](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-Key-Authority) has a separate database and trust settings.

The [credential design](https://github.com/Concord-Voice/Self-Hosted/pull/828) and [new storage fields](https://github.com/Concord-Voice/Self-Hosted/pull/837) prepare for a different sign-in protocol. They do not switch the login flow on an installed server.

## Read the implementation

Start with the part that owns the user action. A community server in the app groups channels and members. An installation can host several communities on the same control plane. A person's account belongs to the selected installation.

| Question | First source to open | What to trace |
| --- | --- | --- |
| Which call changes membership? | [Public OpenAPI description](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/api/openapi.yaml) | Find the method and path. Follow the route to its permission check and database operation. |
| Which metrics appear? | [Admin metrics contract](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/api/admin-metrics.openapi.yaml) and [Admin Console](https://github.com/Concord-Voice/Self-Hosted/wiki/Admin-Console) | Check the contract. Host actions use separate server routes and authorization. |
| Why is a feature missing? | [Capabilities](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features) | Compare the descriptor, client version and channel permissions. |
| Who controls subscriptions during a call? | [Media room manager](https://github.com/Concord-Voice/Self-Hosted/blob/main/services/media-plane/src/lib/roomManager.ts) | Follow the room’s producer and consumers. The control plane owns the authorization decision. |
| Which types do clients share? | [Shared protocol](https://github.com/Concord-Voice/Self-Hosted/tree/main/packages/protocol) and [encryption package](https://github.com/Concord-Voice/Self-Hosted/tree/main/packages/e2ee-client) | Check both packages. Desktop and Mobile have separate repositories. |

For development, use an isolated checkout and disposable data. The development Compose overlay selects the `concordvoice-dev` project and can expose developer tools. The self-host wrapper selects the production and self-host overlays for an operator installation. Keep the model and environment that belong to your task. [Development guide](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/development.md) · [Self-Hosted architecture](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/architecture.md)
