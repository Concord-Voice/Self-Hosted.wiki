A text message and a voice call take different paths through your host. That matters when chat works but nobody can hear you.

## Send a message

1. The sender's device encrypts the message for the conversation.
2. Host nginx forwards the API request to the Go control plane over a loopback connection.
3. The control plane checks identity, membership and permission to send. PostgreSQL stores the ciphertext and routing metadata.
4. The WebSocket hub notifies eligible connected clients. Each recipient's device uses its own keys to read the message.

The hub keeps live connections and channel subscriptions in memory. One control-plane process handles the self-hosted stack. Redis supports short-lived state such as presence and authorization checks. Restarting that process interrupts live connections. Persisted messages remain in PostgreSQL. [Control-plane implementation](https://github.com/Concord-Voice/Self-Hosted/tree/main/services/control-plane/internal)

## Add an attachment

The sender encrypts a private attachment before upload. The control plane handles authorization and object storage. Other participants fetch the encrypted object and decrypt it on their devices. Avatars and banners follow a separate path. The server can read those images, along with account details, channel membership and message metadata.

The same client action can use bundled MinIO or your external bucket. That choice changes who needs to back up the objects. [Storage](https://github.com/Concord-Voice/Self-Hosted/wiki/Storage)

## Join a voice channel

The control plane checks channel access. The client then uses Socket.IO to negotiate a WebRTC transport with the media plane. Its mediasoup workers forward encrypted audio, video and screen-share frames to other call participants. Recipients decrypt them on their devices.

Clients try the advertised media address. If the network blocks a direct path, the client can use short-lived credentials for the coturn relay. NATS carries service events and JetStream carries durable voice commands. Call audio travels over WebRTC.

If two people can chat but a call fails, start with the announced IPv4 address and media ports. Test a relayed call from a separate network. A working API proves little about the path your audio took. [Planning your server](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server)

## What your users see

Clients read `GET /api/v1/server/capabilities` to discover the deployment type, authentication choices and available features. Self-hosted users receive the service's self-hosted entitlement set. That does not configure optional integrations for you. Password sign-in is available. Self-hosted policy disables Google and Apple sign-in. Activity History requires operator configuration and user consent. [Capability contract](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/api/server-capabilities.md)

Server owners manage their communities through the client. An instance administrator can enable a separate Admin Console. Host operations through the optional Host Agent require separate enrollment and authorization. Keep the console and agent setup with the people responsible for the host. [Host Agent guide](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-host-agent.md)

For service boundaries and source paths, see the [Self-Hosted architecture](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/architecture.md).
