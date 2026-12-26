You supply the domain, mail service and any external storage account. The fresh installer generates the passwords that belong to this stack. You do not need a GitHub token to run chat or voice.

Use the installer and Compose files from the same [release](https://github.com/Concord-Voice/Self-Hosted/wiki/Home#release-status). The database and upload settings below describe v0.6.0. For a v0.3.0 bundle, use its [tagged installer](https://github.com/Concord-Voice/Self-Hosted/blob/v0.3.0/infrastructure/deploy/install-selfhost.sh). It takes `CFG_TRUSTED_CIDRS`. Later builds measure the gateway at startup.

## Where the values go

| Item | Owner | How it works |
| --- | --- | --- |
| Wizard or private answers file | You | Supply one literal `CFG_NAME=value` per line for unattended setup. Use the exact answer names below. |
| Root `.env` | Fresh installer | The writer validates the answers, quotes their values for Compose and creates the file with mode `0600`. It refuses to replace an existing file. |
| Container environment | Compose and the wrapper | Compose maps each setting to the service that needs it. Some names change at this step. |
| nginx configuration and TLS files | Installer and host administrator | The installer renders the site. The certificate helper installs the certificate and private key separately. |

For a source rehearsal, run the read-only host checks first. This command needs no answers and writes no files.

```sh
./infrastructure/deploy/install-selfhost.sh --preflight-only --json
```

On a fresh test host, the installer accepts interactive answers or `--env-file PATH`. Keep an answers file outside the checkout. Give only its owner read and write access before entering any credentials.

Use UTF-8 text with Unix line endings. Enter the literal value after the first equals sign. Omit shell quotes, variable references and `export`. The parser rejects unknown or repeated fields.

The wizard hides the SMTP password, storage key pair and feedback token during entry.

Keep the root `.env` private. Never source it as shell code. A full Compose render can print credentials. Use the wrapper's status and health checks below when you share diagnostics. The repository's `.env.example` contains development credentials.

## Prepare an unattended answers file

Use this example for a disposable bundled-storage rehearsal. Replace the documentation domain and address with values reachable from your test clients. The mail server must authorize the sender. Supply the SMTP username and password through the protected answers file when the relay requires them.

```text
CFG_DOMAIN=example.org
CFG_PUBLIC_IP=192.0.2.10
CFG_TLS_MODE=local
CFG_STORAGE_MODE=bundled
CFG_SMTP_HOST=smtp.example.org
CFG_SMTP_PORT=587
CFG_SMTP_FROM=noreply@example.org
CFG_FEEDBACK_ENABLED=no
```

For bundled storage, omit all other `CFG_STORAGE_*` fields. The [installer](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/install-selfhost.sh#L652-L667) rejects them even when empty.

Create the protected file as the deployment user before entering any values. Keep one field per line. The current parser preserves characters after the first equals sign. An empty password for an authenticated relay will fail delivery later even if the host preflight passed.

The interactive wizard hides secret entry, which is simpler for a first rehearsal. An answers file works well when a second rehearsal must repeat the same choices. Each fresh installation still gets newly generated service secrets.

## Domain, network and certificates

| Installer answer | Result | Your input |
| --- | --- | --- |
| `CFG_DOMAIN` | `DOMAIN` | Required. Supply your lowercase base domain, without a scheme, port or service prefix. Compose derives the media URL, origins and default WebAuthn relying party ID. |
| `CFG_PUBLIC_IP` | `PUBLIC_IP` | Required. Use the IPv4 address callers can reach. Confirm the wizard's detected address against your provider or router. The media plane receives it as `ANNOUNCED_IP`. Coturn advertises it for relay traffic. |
| `CFG_TURN_REALM` | `TURN_REALM` | Defaults to the base domain. The control plane and coturn use the same realm for relay authentication. |
| `CFG_TLS_MODE` | Certificate helper command | Choose `letsencrypt`, `import` or `local`. The mode selects a provisioning command. The installer does not store this answer in `.env`. |
| `CFG_CLIENT_IP_MODE` | `NGINX_CLIENT_IP_MODE` | Defaults to `direct`. Choose `cloudflare-aop` only for a configured custom Authenticated Origin Pull setup on the API and base domain. |
| `CFG_CLOUDFLARE_AOP_CA` | nginx trust configuration | Required only in `cloudflare-aop` mode. Give the path to your custom public CA certificate in PEM format. Keep the CA private key with its issuer. |

The installer sets `COTURN_CERTS_DIR` to the host directory for the relay certificate pair. The TLS helper delivers the pair and coturn mounts that directory read-only. Use the renewal instructions for your certificate type. [TLS certificates](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates)

The installer starts `TRUSTED_PROXY_CIDRS` and `TRUSTED_PROXIES` at an exact loopback address. During `up`, the wrapper measures the services bridge and sets both to its exact gateway route. The control plane and media plane use these settings to identify the trusted proxy. Leave them under wrapper control. [Proxy setup and checks](https://github.com/Concord-Voice/Self-Hosted/blob/main/docs/runbooks/selfhost-quickstart.md#trusted-proxy-gateway-provenance)

## Mail and optional feedback

| Installer answer | Runtime setting | Source and use |
| --- | --- | --- |
| `CFG_SMTP_HOST`, `CFG_SMTP_PORT` | `SMTP_HOST`, `SMTP_PORT` | Get the submission host and port from your mail provider or relay administrator. Supply a bare host. The default port is 587. The relay must offer STARTTLS. |
| `CFG_SMTP_USER`, `CFG_SMTP_PASS` | `SMTP_USERNAME`, `SMTP_PASSWORD` | Use the relay's SMTP credentials when it requires authentication. Get them from its mail administration panel. |
| `CFG_SMTP_FROM` | `SMTP_FROM` | Use a bare sender address your provider authorizes. The installer defaults to `noreply@` plus your domain. For `letsencrypt`, the certificate command uses this address when you supply it. If you omit it from the answers file, the command uses `admin@` plus your domain. |
| `CFG_FEEDBACK_ENABLED` | Selects the feedback configuration | Defaults to `no`. The installer writes a reserved repository and a generated placeholder. The control plane disables the integration. |
| `CFG_FEEDBACK_REPO`, `CFG_FEEDBACK_PAT` | `FEEDBACK_REPO`, `FEEDBACK_PAT` | For `yes`, create an issues-enabled GitHub repository. Enter `owner/repo`. Create a fine-grained personal access token for that repository with Issues write access. Submitted feedback goes there. |

The [mail client](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/email/service.go#L219-L257) starts an SMTP connection and requests STARTTLS. An endpoint that expects TLS immediately will fail. If you enter a username, the client uses SMTP AUTH PLAIN after the TLS upgrade.

Verify mail delivery with a test account and an inbox you control. A successful process start does not test mail delivery. For credential rotation, issue a replacement with the provider first. Update the protected configuration, reload the consuming service, and verify delivery before revoking the old credential. Apply the same sequence to an enabled feedback integration.

Before enabling feedback, decide who will review and remove uploaded images. Anyone with a working screenshot link can open it, even if the issue is private. The v0.6.0 installer uses a token. The [newer GitHub App integration](https://github.com/Concord-Voice/Self-Hosted/wiki/Feedback-and-Screenshots) needs separate configuration.

## Storage

| Installer answer | Runtime setting | Source and use |
| --- | --- | --- |
| `CFG_STORAGE_MODE` | `SELFHOST_STORAGE_MODE` | Defaults to `bundled`. Choose `byo-s3` during fresh setup to use an external bucket. The wrapper selects the Compose files for that mode. |
| `CFG_STORAGE_BACKEND` | `STORAGE_BACKEND` | The wizard uses `s3`. An answers file defaults to `s3`. The [validator](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/selfhost-storage.sh#L104-L124) also accepts `minio`, `r2` and `b2`. |
| `CFG_STORAGE_ENDPOINT`, `CFG_STORAGE_REGION` | `STORAGE_ENDPOINT`, `STORAGE_REGION` | Use your provider's bare endpoint host, with an optional port. Supply the region if the provider requires one. |
| `CFG_STORAGE_BUCKET` | `STORAGE_BUCKET` | Use the name of your private bucket. The default is `concord-media`. The control plane checks the bucket at startup. |
| `CFG_STORAGE_USE_SSL` | `STORAGE_USE_SSL` | Defaults to `true`. Keep TLS on for your provider. The installer refuses `false` for public endpoints. |
| `CFG_STORAGE_ACCESS_KEY`, `CFG_STORAGE_SECRET_KEY` | `STORAGE_ACCESS_KEY`, `STORAGE_SECRET_KEY` | Required for BYO. Create a credential for the chosen bucket through your provider. The control plane uses the pair for bucket checks, object access and multipart uploads. |

For bundled storage, the installer sets `MINIO_ROOT_USER`, generates `MINIO_ROOT_PASSWORD` and selects `MINIO_BUCKET`. Compose passes the pair to MinIO. It also maps the pair to the control plane's storage client. The writer retains the MinIO settings in BYO mode for Compose interpolation. The BYO overlay uses the external credentials and leaves the bundled service inactive. [Storage](https://github.com/Concord-Voice/Self-Hosted/wiki/Storage)

## Attachment size

Set `UPLOAD_MAX_SIZE` in the protected runtime configuration at the installation root. This v0.6.0 setting applies to each file in channels and direct messages. Keep it out of the installer answers file.

* Leave it unset for **1 GiB**.
* To set a different limit, use whole bytes from `1048576` (1 MiB) through `4294967296` (4 GiB). For example, `UPLOAD_MAX_SIZE=67108864` sets 64 MiB. Values outside the accepted range stop the control plane at startup.
* Update `docker-compose.yml` with the images. Older files can pass `26214400` even if you never chose a 25 MiB limit.

After the control plane starts with the new configuration, check the [Desktop limit notice and readback](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Messages-and-Uploads). The [capability contract](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/api/server-capabilities.md) describes the value sent to clients.

## Credentials the installer generates

On a fresh v0.6.0 installation, complete the printed database setup before the first `up`. Run `sudo ./infrastructure/deploy/selfhost-db-roles.sh init-secrets` from the installation root. If you already have a database and lost the files, recover them from backup. A new password will fail against the existing database. [Database roles and upgrades](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/selfhost-backup-restore.md#migrations-000229-000230-database-roles)

| Runtime setting | Consumer and purpose | What a change affects |
| --- | --- | --- |
| `POSTGRES_APP_PASSWORD` | The control plane uses the runtime role. | Keep the application and database role credentials in sync. |
| `POSTGRES_PASSWORD` | A marker after setup. The owner password lives in protected files under `/etc/concord-db/secrets`. | Preserve the files in your host backup. The migration service needs the existing database owner password. |
| `REDIS_PASSWORD` | Redis requires the password. The application planes receive it in `REDIS_URL`. | Coordinate the Redis password with both application planes. Redis holds active session and presence state. |
| `JWT_SECRET` | The control plane signs tokens. Both application planes validate tokens. | A signing key change invalidates existing signatures. Restore generates a fresh key and clears old authorization state. Users sign in again. |
| `MFA_ENCRYPTION_KEY` | The control plane encrypts authenticator seeds and phone factors. | Losing the key can make enrolled factors unreadable. Preserve it with the database backup. |
| `TURN_SECRET` | The control plane issues time-limited relay credentials. Coturn checks them with the shared secret. | Change both consumers together. Existing relay credentials can fail after a change. Test a relayed call. |
| `MINIO_ROOT_PASSWORD` | The bundled object store and its control-plane client share this credential. | Change the server and client together. Test upload, download and deletion with a test account. |

### Rotate the MFA encryption key

1. Keep the current key and version with any backups that require them. The default `MFA_ENCRYPTION_KEY_VERSION` is 1.
2. Stop services that can still write with the old key. Configure the new key and version together. Put old keys in `MFA_ENCRYPTION_KEYS_RETIRED` for decryption.
3. Run [mfa-rekey](https://github.com/Concord-Voice/Self-Hosted/tree/v0.6.0/services/control-plane/cmd/mfa-rekey) for stored authenticator seeds and verified phone factors. A pending phone enrollment or replacement can still need an older key until the request finishes or expires.
4. Keep that key available and repeat the check until the tool exits successfully. Test each method you support before retiring the key from the running service.

[Phone factor rotation](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/phone-mfa.md) · [Phone verification](https://github.com/Concord-Voice/Self-Hosted/wiki/Phone-Verification)

## Service identity and feature settings

| Setting | Source | Effect |
| --- | --- | --- |
| `ENVIRONMENT`, `INSTANCE_TYPE` | The installer sets `production` and `self-hosted`. | Apply production checks and self-hosted product policy. The API reports capabilities to clients. |
| `CONTROL_PLANE_REPLICA_COUNT` | The installer sets 1. | The WebSocket hub tracks connected clients in process memory. Keep one control-plane replica. |
| `ACTIVITY_HISTORY_CLUSTER_ENABLED` | The installer sets `false`. | The operator activates the feature through the drained rollout procedure. Ordinary startup leaves it off. |
| `CFG_ACTIVITY_HISTORY_OPERATOR_NAME`, `CFG_ACTIVITY_HISTORY_PRIVACY_POLICY_URL` | Populate `ACTIVITY_HISTORY_OPERATOR_NAME` and `ACTIVITY_HISTORY_PRIVACY_POLICY_URL` from your own disclosure. | Optional. Enter the operator name and an absolute HTTPS policy URL for the consent flow. Missing disclosure keeps consent unavailable. |
| `WS_EVENT_BUDGET_ENABLED`, `WS_EVENT_BUDGET_SCALE_PERCENT` | The installer sets `false` and `100`. | Both keys must exist. Production Compose passes them to the control plane. Use lowercase booleans and whole percentages from 25 to 400. |

Optional service settings, such as the Admin Console and the Klipy GIF integration, have their own configuration. `ADMIN_CONSOLE_ENABLED` defaults to false. The Admin Console uses separate WebAuthn settings for its domain, allowed origins and security keys. Configure that trust boundary before enabling it. [Admin Console](https://github.com/Concord-Voice/Self-Hosted/wiki/Admin-Console) · [Host Agent controls](https://github.com/Concord-Voice/Self-Hosted/wiki/Host-Actions)

For the GIF picker, get `KLIPY_API_KEY` from your Klipy account. An empty key keeps the integration off. The optional `KLIPY_CUSTOMER_ID_KEY` keeps each user’s recent-GIF identity stable when you replace the API key. Generate a separate high-entropy secret for this setting. [Optional integration settings](https://github.com/Concord-Voice/Self-Hosted/blob/main/.env.example)

Desktop v0.6.3 corrects a [client configuration request](https://github.com/Concord-Voice/Desktop/releases/tag/v0.6.3) that can affect the picker. After you confirm the server setting, [test GIF search and preview](https://github.com/Concord-Voice/Desktop/wiki/Sending-files-and-GIFs#find-or-receive-a-gif).

## Member sign-in options

* **Security keys.** Compare `WEBAUTHN_RP_ID` with the exact API hostname members enter. Check `WEBAUTHN_RP_ORIGINS` for that HTTPS origin. The [production defaults](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docker-compose.production.yml) use the base domain for the ID. Review [Desktop sign-in](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In#check-a-security-key-or-device-prompt) before changing an existing relying party.
* **Phone verification.** Leave `PHONE_MFA_ENABLED` off to run without a phone provider. For an opt-in deployment, follow the [phone MFA runbook](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/phone-mfa.md). It covers Twilio Verify credentials, routes, consent and rollback. Confirm `auth.phoneMfa` and test enrollment, sign-in and recovery with a dedicated account.
* **Email.** Test your SMTP configuration separately. Enabling phone verification does not replace registration email.

## Optional account-key authority

For standard v0.6.0 installations, leave all four `ACCOUNT_AUTHORITY_*` client settings unset. Empty values can still trigger a configuration error. The optional authority has a separate database and protected files. The standard Compose configuration does not connect the control plane to it.

Run `authority init` only if the installation has no accounts. With existing accounts, `authority upgrade` prepares the service and leaves those accounts unenrolled. Check the [setup, backup and renewal instructions](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-Key-Authority) first.

## Settings added after v0.6.0

Check the [Compose mappings](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docker-compose.production.yml) and [signup settings](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/pkg/config/signup_mfa.go). Keep these runtime settings out of the installer answers file.

| Setting | What to check |
| --- | --- |
| `REQUIRE_MFA_AT_SIGNUP` | Defaults to false on Self-Hosted. Before requiring a second factor, complete a test registration with a compatible client. Check `auth.mfaRequiredAtSignup`. |
| `TERMS_URL`, `PRIVACY_POLICY_URL` | Supply public HTTPS links if you set them. Open the links advertised in `auth.termsUrl` and `auth.privacyPolicyUrl` as a new user. |
| `PHONE_MFA_MOBILE_POLICY_URL` | Review the policy shown during [phone enrollment](https://github.com/Concord-Voice/Self-Hosted/wiki/Phone-Verification#changes-after-v060). It has its own setting. |

Personal Activity History consent and [member activity dates](https://github.com/Concord-Voice/Self-Hosted/wiki/Member-Activity-and-Pruning) serve different purposes. Standard Compose does not pass the optional pruning switch. Turning on personal history does not enable pruning.

## Check the result

1. Check the owner and permissions of the root `.env` with `stat -c '%a %U' .env` on Linux. Expect mode `600`.
2. After setup, run `./infrastructure/deploy/concord-selfhost status --json`.
3. Run `./infrastructure/deploy/concord-selfhost health --json`. Look at each named check if the command fails.
4. Use two test devices to send a message, open an attachment and complete a call from another network.
5. Store an encrypted, access-controlled backup away from the host. Include the external bucket in your recovery plan for BYO storage.

Check the [v0.6.0 installer](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/infrastructure/deploy/install-selfhost.sh) for the fresh-install fields. Follow each setting through the files for your release.

* [Base Compose file](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docker-compose.yml)
* [Production settings](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docker-compose.production.yml)
* [Self-Hosted settings](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docker-compose.selfhost.yml)
* [External storage settings](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docker-compose.byo-s3.yml)
