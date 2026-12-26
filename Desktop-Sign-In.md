Use the address your operator gives you. A self-hosted instance has its own accounts. You do not need a hosted Concord Voice account.

These steps use Desktop v0.6.3 and Self-Hosted v0.6.0. See [features that need a newer server](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Sign-In#features-that-need-a-newer-server) for passkeys and backup email addresses.

For a phone, follow [Mobile sign-in](https://github.com/Concord-Voice/Mobile/wiki/Sign-in-and-saved-sessions). If the server requires separate consent to its terms and privacy policy, [check Mobile compatibility](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features#desktop-works-but-mobile-cannot-connect) first.

## Connect to the right instance

1. On **Choose how you connect**, select **Connect to Self-Hosted Server**.
2. Select **Continue**.
3. Enter the HTTPS address of the API, such as `https://api.example.org`. Leave out paths, usernames and passwords.
4. Select **Connect to Server**.
5. If Desktop asks for trust, check the hostname and resolved address. If either looks wrong, select **Cancel** and ask the operator.
6. For the expected server, select **Trust This Server**. Desktop remembers the choice on this device.

If you use more than one instance, check the selected connection before you sign in or accept an invite. Desktop keeps sessions separate by server address. [Desktop connection guide](https://github.com/Concord-Voice/Desktop/wiki/Connecting-to-a-Self-Hosted-Server) · [Desktop connections](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/docs/self-hosted-client.md#connection-model)

At **Welcome Back**, enter your email and password and select **Sign In**. Complete any verification prompt. If you already have this connection open, you can start here. Google and Apple sign-in are unavailable on self-hosted instances.

A separate **Allow calls on this server?** prompt names the media endpoint. Check it with the operator before you select **Allow Calls**. If the connection reloads, join the call again.

If you cannot reach **Welcome Back**, check the [certificate](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates) and [server responses](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features). Give members the final API address. Desktop checks the server address during sign-in and can refuse redirects.

## Create an account on this instance

1. Select **Create one** below the sign-in form for your self-hosted connection.
2. Enter your email address, username and password. Confirm the password.
3. Review the age requirement, Terms of Service and Privacy Policy. If you meet the requirements and agree, complete the checkboxes.
4. Select **Create Account**.
5. On **Verify your email**, enter the six-digit code from the displayed mailbox. Use **Send new code** after the countdown if necessary.
6. On **Protect Your Account with Two-Factor Authentication**, select **Authenticator App (TOTP)** or a supported security key. Follow the setup prompts.
7. Save any backup codes and recovery key in a safe place. Select **Continue to Concord** when available.

When setup is optional, **Skip for now** opens the app. You can return to **Settings → Security → Multi-Factor Authentication** later. If the server changes during verification, return to the original connection. Start again there if the registration expired.

## Check a security key or device prompt

Desktop opens a separate HTTPS window for security keys, Windows Hello and Touch ID. Check the hostname before you respond. If another enrolled method is available, select **Choose another form of verification** to use it.

Operators can check `auth.mfaMethods` for `webauthn`. The addresses must also match. Check the user settings separately from the Admin Console settings.

| For a member connecting to `https://api.example.org` | What to check |
| --- | --- |
| `WEBAUTHN_RP_ID` | Desktop expects `api.example.org`. Production Compose defaults to `DOMAIN`, which can be the parent domain `example.org`. Desktop rejects that mismatch. |
| `WEBAUTHN_RP_ORIGINS` | The list must include the full HTTPS origin that Desktop uses, including any nondefault port. |

Test enrollment and sign-in with a test account before you rely on a key. Changing the relying party can make existing credentials unusable. Keep another sign-in method available.

If you enable MFA during another sign-in or session refresh, the server can request the new factor there. Use the factor you just confirmed. If you signed out during setup, sign in and start setup again.

## Add a phone or pair it with email

Phone verification is off by default. The operator must [configure and test phone verification](https://github.com/Concord-Voice/Self-Hosted/wiki/Phone-Verification). Check `auth.phoneMfa` in the [server capabilities](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features). The server also decides which accounts can add or replace a phone.

1. Open **Settings → Security → Multi-Factor Authentication**. Set up an authenticator app or security key first.
2. Select **Set up phone verification** or **Change phone number**.
3. Enter the number with `+` and its country code.
4. Choose **Text message (RCS when available)** or **WhatsApp**, if offered. Text can arrive as SMS on the first request. WhatsApp can also fall back to SMS. Message and data rates may apply.
5. Review the policies and consent for that delivery method. If you agree, check the box and select **Send code**.
6. Confirm your identity. Check the masked number and enter the phone code. If prompted, enter the separate code from your primary email.
7. Select **Verify phone**. Check that the masked number appears in Settings.

**Retry phone status** checks eligibility without sending a code. If a code is late, wait until **Didn’t receive a code?** appears. If you change delivery methods, review the new consent prompt.

You can manage email and phone separately. **Hardened Mode** pairs them as **Email + phone verification**. Both must be active and available for sign-in. Enter the email code first, then the phone code. Recovery requires both codes when paired.

Self-Hosted v0.6.0 requires a separate authenticator app or security key for paired sign-in. Keep at least one of these available for sign-in. The server refuses to remove the last one or reserve it for recovery while the pair is active.

To keep email and withdraw phone consent, turn off **Hardened Mode** first. Select **Remove phone verification** and confirm your identity. For a lost phone or password, see [Account and device recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery).

## Features that need a newer server

Desktop v0.6.3 includes the following account controls. Self-Hosted v0.6.0 lacks the corresponding server changes. These steps apply to [Self-Hosted source at 266475e31](https://github.com/Concord-Voice/Self-Hosted/commit/266475e3196d59e73f2a97813811b9705eeb1e8a).

* **Registration.** The server requires explicit acceptance of the terms and privacy policy. Operators can supply HTTPS links in `TERMS_URL` and `PRIVACY_POLICY_URL`. These settings are separate from the phone disclosures.
* **Required setup.** Self-Hosted defaults `REQUIRE_MFA_AT_SIGNUP` to `false`. When `auth.mfaRequiredAtSignup` is true, enroll an authenticator app, supported passkey or security key before continuing. Email and phone alone cannot complete this step.
* **Passkeys.** If `auth.passkeysSupported` is true, look for **Set Up Passkey** or **+ Add Passkey** under **Multi-Factor Authentication**. Select **Sign in with a passkey** at your next sign-in. Complete the device prompt. Desktop still asks for your password to open encrypted messages.
* **Email addresses.** Expand **Account & Backup Emails** under **Multi-Factor Authentication**. If you see **Could not load backup emails**, check server support before troubleshooting mail delivery.

On a compatible server, you can choose a different mailbox for email MFA codes.

1. Select **+ Add Verified Backup Email**. Enter the address and confirm your identity.
2. Select **Send Verification Code**. Enter the code from that mailbox and select **Verify Backup Email**.
3. Wait for **Verified & ready for MFA**. An address in its waiting period cannot receive MFA codes yet.
4. Choose the address under **Email MFA delivery target**. Confirm your identity and select **Save Delivery Target**.
5. Look for **Email MFA delivery target updated.**

This changes where email MFA codes go. You can have up to two verified backup addresses. To change the account address, use **Change Primary Email** and confirm the code at the new address. The server reserves the previous primary address for 72 hours.

## Changes to the connection prompt after v0.6.3

[Desktop #570](https://github.com/Concord-Voice/Desktop/pull/570) shows the normalized server URL and limits the initial check to the displayed addresses. On either build, compare the prompt with the address your operator supplied. Cancel if they do not match.

## Sources

* [Desktop sign-in screens](https://github.com/Concord-Voice/Desktop/tree/v0.6.3/desktop/src/renderer/components/Auth) · [Server approval](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/main/main.ts#L3140-L3218)
* [Desktop WebAuthn origin](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/main/webauthnCeremony.ts#L109-L121) · [Production defaults](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docker-compose.production.yml#L199-L217)
* [Phone verification](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/docs/phone-mfa.md) · [Released server capabilities](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/servercapabilities/handlers.go)
* [Paired sign-in requirements](https://github.com/Concord-Voice/Self-Hosted/pull/783) · [Sign-in during setup](https://github.com/Concord-Voice/Self-Hosted/pull/792)
* [Newer server capabilities](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/servercapabilities/handlers.go) · [Signup policy](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/pkg/config/signup_mfa.go)
* [Backup email controls](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Settings/BackupEmailsSection.tsx) · [Backup email support](https://github.com/Concord-Voice/Self-Hosted/blob/266475e3196d59e73f2a97813811b9705eeb1e8a/services/control-plane/internal/mfa/backup_emails.go)
