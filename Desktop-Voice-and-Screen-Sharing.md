To check a new installation, use two ordinary member accounts on different networks. Test speech in both directions before you share a screen. These steps cover Desktop v0.6.3 with Self-Hosted v0.6.0.

For a DM call, see [Desktop call controls](https://github.com/Concord-Voice/Desktop/wiki/Calls-and-screen-sharing#start-or-answer-a-call). The [December 26 Mobile build](https://github.com/Concord-Voice/Mobile/wiki/Home#where-are-my-servers-and-alerts) has no calling screen.

## Join a voice channel

1. Open the same voice channel on both computers.
2. Select **Join Voice**. If you are in another call, select **Switch to Voice**.
3. Select **Undeafen** and **Unmute** if you see them. Desktop keeps these choices when you switch directly between calls.
4. Take turns speaking. Confirm that each person can hear the other.

If you switch connections during a call, check both names in the [switch prompt](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/main/captureCeremony.ts). **Stay on** keeps the existing call. **Join on** ends it and moves you to the new call. Desktop uses the microphone, camera and screen capture on one connection at a time.

With Desktop in focus, the default shortcuts are **Ctrl+Shift+M** for mute and **Ctrl+Shift+D** for deafen. On macOS, use **Command** in place of **Ctrl**. These shortcuts also work when you open Direct Messages during a call.

### Desktop cannot find the microphone

If **Unable to join voice** names the microphone, select **Choose microphone**. Select an available input in settings. To use the system default instead, select **Switch to Default microphone** when the dialog offers it.

Check the operating system's microphone permission for Concord Voice. Check [Microphone Level](https://github.com/Concord-Voice/Desktop/wiki/Settings-%E2%80%90-Audio-%26-Video#microphone-level) if your input stays silent. Then join the channel again. If the microphone control says **Muted** and you cannot change it, ask a moderator to check your status.

### Only one member or channel fails

Check the member's [effective permissions](https://github.com/Concord-Voice/Self-Hosted/wiki/Community-Permissions-and-Moderation), including channel overrides. The media server applies these checks to server voice channels. Direct message (DM) calls use separate access rules.

| Action | Permissions to check |
| --- | --- |
| See and join the channel | **View Voice Channels** and **Join Voice** |
| Send microphone audio | Channel access plus **Speak** |
| Send camera video or share a screen | Channel access plus **Video** and **Screen Share** together, even for the camera alone |
| Include sound with the screen | All screen permissions plus **Speak** |

If several members can chat but cannot call, ask the operator to [check voice and TURN](https://github.com/Concord-Voice/Self-Hosted/wiki/Voice-and-TURN-Checks). A successful text message tests a different route.

## Share a screen with sound

1. Select **Screen** in the call controls.
2. Under **Screens** or **Windows**, select a thumbnail.
3. Check **Stream Audio** before you share. Desktop remembers your choice.
4. Select **Resolution** and **Frame Rate**. Desktop can reduce the frame rate to fit the stream limits for this call.
5. Select **Share**. Ask the other person to select **Tune In** below your picture.
6. Confirm that they see the correct image and hear only the intended sound.

| Stream Audio | What the other person can hear |
| --- | --- |
| **Off** | No sound from the share. Your microphone has its own mute control. |
| **Desktop** | All computer sound, including alerts and apps on other monitors. This option applies to whole screens on Windows and macOS. |
| **App** | Sound from one app, which can have several windows. On Linux the audio app can differ from the window on screen. |

**Windows and macOS.** For app sound, select a window. App capture requires Windows build 20348 or later, or macOS 14.4 or later. If macOS denies screen capture, allow screen recording for Concord Voice in **System Settings → Privacy & Security**. Restart the app.

**Linux.** App sound requires the x64 build and PipeWire 1.0 or later. Start playback in the app. Turn on **Stream Audio**. Select **Refresh audio apps**. Choose the app under **Audio App**.

If the list stays empty, turn off **Stream Audio** to share video alone. Linux has no whole-computer audio option. The Linux arm64 build supports screen video without shared sound.

On any platform, use **Switch** to change the screen or window during a share. Check the audio choice again. Use **Stop** to end the share.

### Viewers see the picture but hear no sound

If the viewer sees **Unmute screen audio**, ask them to select it. Then check **Screen share volume** on the shared stream. These controls appear when the stream carries audio. A moderator can deafen a viewer. That action disables both controls.

If you still hear nothing, check [which app supplies the sound](https://github.com/Concord-Voice/Desktop/wiki/Sharing-computer-audio).

### Desktop reports a share limit

A self-hosted voice channel supports up to 16 simultaneous screen shares. A single Desktop client can tune in to five, including its own. If **Screen share limit reached** appears, ask a sharer to stop. If you cannot watch another share, select **Tune Out** on one you already watch.

## Keep the call in view or reconnect

* Select **Pop Out** for a separate call window. **Return to call** opens the call in the main window. **Close pop-out** keeps you connected. Select **Leave Voice** to disconnect.
* The server can keep a **Disconnected** participant in the list for [up to 60 seconds](https://github.com/Concord-Voice/Self-Hosted/wiki/Voice-and-TURN-Checks#when-a-participant-disconnects). Desktop's countdown starts at ten seconds or less. Select **Rejoin** before it ends or **Leave** to release your place. If the notice only offers **Close**, open the channel and join again.
* When an update requests a restart, choose **Stay in Call** to wait. **Restart & Update** disconnects you. If Desktop offers to reconnect after the update, **Rejoin** starts with your microphone muted.

### A DM shows the result only after the call ends

Self-Hosted v0.6.0 does not send live call updates to DM history. [Self-Hosted #833](https://github.com/Concord-Voice/Self-Hosted/pull/833) added this support after v0.6.0. With that change, Desktop can show when a call starts or someone answers. A missing live entry alone does not mean that the call failed.

## Source references

* [Voice controls](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Voice/VoiceControls.tsx) · [Microphone recovery](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Voice/VoiceJoinErrorNotice.tsx) · [Rejoin prompts](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Voice/VoiceRejoinPrompt.tsx)
* [Screen picker](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/components/Voice/ScreenSharePicker.tsx) · [Audio choices](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/utils/policy/screenAudioCapability.ts) · [Native audio support](https://github.com/Concord-Voice/Desktop/tree/v0.6.3/desktop/native/concord-audiocap/rt/platform)
* [Channel permissions and share limits](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/media-plane/src/lib/roomManager.ts) · [Desktop viewing limit](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/stores/voice/voiceStore.ts) · [DM call history](https://github.com/Concord-Voice/Desktop/blob/v0.6.3/desktop/src/renderer/hooks/messaging/useLiveCall.ts)
