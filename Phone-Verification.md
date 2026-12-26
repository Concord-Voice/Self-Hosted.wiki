Phone verification is optional. Self-Hosted v0.6.0 starts with `PHONE_MFA_ENABLED=false`. You can keep email verification over SMTP without a Twilio account.

This page is for the operator. For the steps a member sees, use [Add a phone or pair it with email](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In#add-a-phone-or-pair-it-with-email).

**Can Mobile accept a phone code?**

The [Mobile pre-alpha](https://github.com/Concord-Voice/Mobile/blob/8f8a7e10c72c06963b0499a642a9f26bf7f0f1bb/src/ui/SignIn.tsx#L549-L574) has no phone-code option under **Two-step check**. Review the [Mobile sign-in choices](https://github.com/Concord-Voice/Mobile/wiki/Sign-in-and-saved-sessions) before you recommend Hardened Mode. A member who needs both codes for recovery should use [Desktop](https://github.com/Concord-Voice/Desktop/wiki/Recovering-your-account).

## Before you enable phone verification

1. Test registration and email codes through your SMTP service.
2. Check that each participating client supports phone enrollment, sign-in and recovery. Keep an authenticator app or security key available for sign-in.
3. Prepare a separate Twilio Verify Service for each environment. Leave the SMS-to-WhatsApp override off. To offer WhatsApp, prepare its sender and templates first.
4. Publish the consent text, terms and privacy notice. Describe how you use the number, any message and data rates, and how to withdraw consent.
5. Explain that a text can arrive as SMS on the first request, even where RCS is available. A WhatsApp request can also fall back to SMS.

## Prepare the settings

Use the protected configuration file in the installation root. See [Configuration and secrets](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets). The installer writes the disabled setting. The wrapper clears shell overrides for the phone settings. Keep credentials, codes, phone numbers and full configuration output out of tickets and logs.

| Setting in v0.6.0 | What to supply |
| --- | --- |
| `PHONE_MFA_ENABLED` | Leave this at `false` until the deployment is ready. Use `true` in the candidate configuration. |
| `TWILIO_VERIFY_SERVICE_SID` | The dedicated Verify Service identifier. |
| `TWILIO_VERIFY_API_KEY_SID` and `TWILIO_VERIFY_API_KEY_SECRET` | A restricted key for Verify and its secret. |
| `PHONE_MFA_DESTINATION_HMAC_KEY` | An independent lookup secret of at least 32 bytes. Never reuse an active or retired MFA encryption key. |
| `PHONE_MFA_ROUTES` | `text`, `whatsapp` or `text,whatsapp`. List each method once. |
| `PHONE_MFA_CONSENT_VERSION` | The revision of the published disclosure. Change this when the terms of consent change. |
| `PHONE_MFA_TERMS_URL` and `PHONE_MFA_PRIVACY_URL` | Public HTTPS links without credentials or fragments. |
| `PHONE_MFA_CONSENT_RETENTION_DAYS` | How long to keep a consent receipt after withdrawal or replacement. The default is 30 days. The range is 1 to 3650. |

The server encrypts enrolled numbers with the MFA encryption key. Keep the lookup secret and encryption keys with your protected backups. The two keys serve different purposes. Follow the [rotation procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/phone-mfa.md#what-the-service-stores) before changing either key.

## Check the candidate and start the service

1. [Start the compatible release](https://github.com/Concord-Voice/Self-Hosted/wiki/Running-the-Server) with phone verification off. Let its migrations finish. Retire any older control-plane replicas before enabling delivery.
2. Run the check below with the candidate control-plane binary and its proposed environment. The check reads process variables directly. Editing the host configuration does not change a running container.

```sh
./main phone-mfa validate --require-enabled
```

Expect `phone MFA configuration valid`. A failure names the setting to check. This offline command does not contact Twilio or the database. It cannot confirm delivery.

3. Check that all replicas use the same version, service, routes, consent text and key versions. For a restricted rollout, close new sends before activation. Test your account policy in isolation with simulated delivery. The standard server has no account allowlist by default.
4. Apply the checked configuration through your normal rollout. Check service health. From the installation root, confirm the container name with `./infrastructure/deploy/concord-selfhost status`.
5. Check the public response and the dispatch state. Replace `api.example.org` with your API host. The commands use the standard container name.

```sh
curl --fail --silent --show-error https://api.example.org/api/v1/server/capabilities
docker exec concordvoice-control-plane ./main phone-mfa status
```

| Check | Expected result |
| --- | --- |
| Public `auth.phoneMfa` | `enabled` is true. `routes`, `consentVersion` and disclosure links match the configuration. |
| Delivery state | `admission_open=true` permits new sends. A closed gate can still have a public phone capability. |
| Account status | With `enrollmentPolicyVersion: 1`, Desktop checks `enrollment_allowed` before it offers setup or replacement. A closed gate returns false for everyone. |

The public capability describes the service. It cannot tell you whether a particular member may enroll. If the status request fails, wait for a valid response before offering enrollment.

## Test sign-in and recovery

Use a dedicated test account and a number you control. Open delivery only when you are ready for eligible accounts to request codes.

1. Use [Desktop phone setup](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In#add-a-phone-or-pair-it-with-email). Check the sender, delivery choice and disclosure before requesting a code.
2. Verify the phone. Confirm that Settings shows only a masked number. Sign in with the phone, then test the independent sign-in method.
3. If you offer **Hardened Mode**, test the email code first and the phone code second.
4. Start [account recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery). Verify email first. Complete all additional checks, including any required authenticator or security key. Stop before a destructive reset.
5. Verify removal on the test account. Turn off **Hardened Mode** first if necessary. Select **Remove phone verification** and confirm your identity. Check that email still works.

**Phone code arrived, email did not.** Keep the original account and session open. For an enrollment that requires both codes, retry delivery after the cooldown and before the request expires. A phone code alone cannot complete this enrollment. See the [enrollment responses](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/phone-mfa.md#route-gates-and-wire-checks).

If status fails, **Retry phone status** checks eligibility without sending a code. If delivery fails, respect the retry timer and any longer `Retry-After` delay. Changing methods uses the same send budget. A timeout can leave delivery uncertain. Keep the reservation intact and use another available sign-in method.

## Pause new sends or disable the feature

Run these commands on the intended deployment. All sending replicas must support the dispatch gate. The gate starts open on a new installation. Use the running container so the command uses the correct database.

```sh
docker exec concordvoice-control-plane ./main phone-mfa close
docker exec concordvoice-control-plane ./main phone-mfa status
```

Record the closed `revision`. Require a successful status check with `admission_open=false` and `pending=0` at that revision. A timeout alone does not confirm closure. If permits remain, keep the gate closed and follow the [stuck permit procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/phone-mfa.md#disable-and-rollback).

* **Temporary pause.** Messages already accepted can arrive. A pending code can still work if the account policy allows it. To resume, replace `N` with the confirmed closed revision. Run `docker exec concordvoice-control-plane ./main phone-mfa reopen --revision N` and check status again.
* **Feature disable.** Close and drain delivery first. Drain the replicas and set `PHONE_MFA_ENABLED=false` everywhere. Restart the compatible release. Confirm that `auth.phoneMfa` disappears and SMTP still works. Disabling delivery stops phone checks but preserves enrolled factors and recovery requirements.
* **Older server version.** Stop before a downgrade. Verify alternate sign-in and recovery for every affected account. Remove enrolled factors through authenticated account controls. Wait for pending requests to expire. Check retained consent records and migrations against the [rollback procedure](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/phone-mfa.md#disable-and-rollback).

Even with delivery disabled, the authenticated owner can check status at `GET /api/v1/mfa/phone`. The owner can withdraw through `POST /api/v1/mfa/phone/disable` after the required identity checks. If the Desktop controls disappear, verify the available sign-in methods before planning withdrawal.

## Changes after v0.6.0

[Server source at 266475e31](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/docs/runbooks/phone-mfa.md) adds `PHONE_MFA_MOBILE_POLICY_URL` for a public HTTPS Mobile Verification Policy. It defaults to the Concord Voice Mobile Verification Policy.

The newer server distinguishes a known refusal from an uncertain delivery. A refused first send releases the number. A refused retry preserves the previous code and reservation. Addresses in one IPv6 /64 share the rate limit.

## Sources

* [Operator runbook](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/runbooks/phone-mfa.md) · [Configuration checks](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/pkg/config/phone_mfa.go)
* [Control commands](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/cmd/server/phone_mfa_control.go)
* [Container name](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docker-compose.yml#L234-L241) · [Production settings](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docker-compose.production.yml#L196-L208)
* [Server capabilities](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/servercapabilities/handlers.go#L251-L262) · [Account status and removal](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/mfa/phone_settings.go#L484-L518)
* [Desktop phone verification](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/docs/phone-mfa.md)
