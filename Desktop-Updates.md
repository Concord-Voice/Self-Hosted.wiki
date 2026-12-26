To check the installed app, open **Settings → About & Updates**. Expand **Client Info** and read **App Version**. Updating the server does not install Desktop on a member’s computer. For a server upgrade, check the [server release guide](https://github.com/Concord-Voice/Self-Hosted/wiki/Server-Release-Guide) for the minimum supported Desktop version.

## Install an update

1. Finish your call and save any [important drafts](https://github.com/Concord-Voice/Self-Hosted/wiki/Account-and-Device-Recovery#where-unsent-drafts-went). Desktop v0.6.3 discards older plaintext drafts.
2. Open **Settings → About & Updates → Update Settings**. Select **Check for Updates**.
3. If Desktop offers a new app version, select **Download**.
4. When the version is ready to install, select **Restart Now**.
5. Reopen **About & Updates → Client Info**. Confirm the new **App Version**.
6. Connect to the same instance. Send a new message and open an attachment on another authorized device.

On **Stable**, you can also enable **Automatic Updates on Startup**. Desktop then checks for updates before sign-in. Allow time for the download, installation and restart.

Cannot sign in? Check the [installation guide](https://github.com/Concord-Voice/Desktop/wiki/Installing) or the [official Desktop releases](https://github.com/Concord-Voice/Desktop/releases) for your system. If your organization manages the app, ask the administrator for the approved package.

## Choose an update channel

Expand **Update Settings** under **About & Updates**. In Desktop v0.6.3, **Update Channel** controls which updates the app requests. For a repeatable test on a self-hosted instance, choose **Stable**. Restart if Desktop asks you to.

| Channel | What to expect on a self-hosted connection |
| --- | --- |
| **Stable** | The app uses its built-in interface. You can choose whether it updates automatically at startup. |
| **Pre-Release** | Startup updates are mandatory. Desktop still uses the built-in interface for a self-hosted server. The nightly interface applies to the hosted service. |
| **Pilot** | Unavailable on self-hosted connections. The [Pilot feed](https://github.com/Concord-Voice/Self-Hosted/pull/809) requires the hosted service. A community role cannot enable it. |

An interface refresh and an app update are separate operations. If you see **Load latest UI**, that action does not install a new Desktop version.

## If an update does not appear

* Check whether Desktop already shows the target **App Version**. A public release can reach devices in stages.
* If the channel control refuses a change, let the current download or installation finish.
* If Desktop repeatedly fails after an update, record the operating system, installed version, proposed version and exact error. Desktop can withhold a version after repeated startup failures. Keep the update checks in place.
* If the server reports `CLIENT_VERSION_TOO_OLD`, compare the installed build with the [server’s version requirements](https://github.com/Concord-Voice/Self-Hosted/wiki/Client-Compatibility-and-Features#handle-a-client-version-refusal). A successful sign-in alone does not test encryption key delivery.

For a warning about a publisher, signature or download, see [Desktop update problems](https://github.com/Concord-Voice/Desktop/wiki/Updates-and-update-problems#if-desktop-refuses-an-update).

## What changed after v0.6.3

The [December 26 change on Desktop main](https://github.com/Concord-Voice/Desktop/pull/571) centers the update dialog. **What’s New** then shows only the versions in your upgrade. On v0.6.3, use **App Version** to confirm the installed build even if you see older notes.

[Desktop #572](https://github.com/Concord-Voice/Desktop/pull/572) changes the messages for blocked updates. Desktop also checks the downloaded macOS archive. If an update reports a certificate or installer signature failure, stop the installation. Record the exact message and version. Check the official release before retrying.

[Desktop v0.6.3 release](https://github.com/Concord-Voice/Desktop/releases/tag/v0.6.3) · [Update controls](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Settings/AboutUpdateSection.tsx) · [Channel choices](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Settings/UpdateChannelPicker.tsx) · [Interface selection](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/main/spaLoader.ts) · [Staged updates](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/main/updater.ts) · [Startup checks](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/main/updateSafety.ts)
