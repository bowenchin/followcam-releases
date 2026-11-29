# FollowCam

FollowCam keeps a speaker in frame. It watches a camera feed, finds the people on stage, and steers a DJI RS gimbal over Bluetooth so the camera follows whoever you pick. An operator clicks the speaker, and can take over with the joystick at any time.

This repository only holds the downloads. Get them from [Releases](../../releases/latest).

**New to FollowCam? Read the [user guide](USER_GUIDE.md).** It covers setup, a service from start to finish, and what to do when something goes wrong.

## Download

| Computer | File |
| --- | --- |
| Mac (Apple Silicon) | `FollowCam-<version>.dmg` |
| Windows 10/11, 64-bit | `FollowCam-<version>-Setup.exe` |

On a Mac, open the .dmg and drag FollowCam to Applications. On Windows, run the Setup .exe.

## First launch

The apps are not signed yet, so your computer warns you the first time.

- **Mac:** macOS blocks FollowCam the first time. Allow it once in System Settings, as described in [The Mac won't open FollowCam](#the-mac-wont-open-followcam).
- **Windows:** if SmartScreen says "Windows protected your PC", click **More info**, then **Run anyway**.

## Check your download

Each release includes `SHA256SUMS.txt`. Compare it with your file.

- macOS: `shasum -a 256 FollowCam-<version>.dmg`
- Windows (PowerShell): `Get-FileHash FollowCam-<version>-Setup.exe -Algorithm SHA256`

The hash printed must match the line for that file in `SHA256SUMS.txt`.

## What you need

- A DJI RS 4 gimbal, connected over Bluetooth
- An HDMI capture card, to bring the camera picture into the laptop

## FAQ

### The Mac won't open FollowCam

FollowCam isn't notarized by Apple yet (that needs a paid Apple Developer account), so macOS blocks it the first time. Depending on your macOS version you see *"Apple could not verify "FollowCam" is free of malware"* or *"FollowCam" cannot be opened because the developer cannot be verified*. You only need to allow it once per Mac:

1. Click **Done** (or **OK**) on the warning. Don't click **Move to Trash**.
2. Open **System Settings › Privacy & Security**.
3. Scroll down to **Security**. You'll see *"FollowCam" was blocked to protect your Mac*. Click **Open Anyway**.
4. Enter your Mac password (or use Touch ID), then click **Open Anyway** in the dialog that follows.

FollowCam opens, and opens normally from then on. On macOS 15 (Sequoia) and later, right-click › Open no longer skips this check, so use the steps above.

### There's no "Open Anyway" button

The button only appears for about an hour after macOS blocks the app. Open FollowCam again from Applications, click **Done**, and go straight back to **System Settings › Privacy & Security**.

If it still isn't there, your Mac may be managed by an organisation that only allows approved apps. Ask whoever manages it.

### The Mac says "FollowCam is damaged and can't be opened"

The app isn't broken. This happens when the "downloaded from the internet" mark on the app doesn't match its signature. Make sure FollowCam is in Applications, then open Terminal (Applications › Utilities › Terminal) and run:

```bash
xattr -dr com.apple.quarantine /Applications/FollowCam.app
```

This removes the download mark, so macOS stops checking the app. Only do this with a copy of FollowCam you downloaded from this page's [Releases](../../releases/latest), and check it against `SHA256SUMS.txt` first (see [Check your download](#check-your-download)).

### FollowCam can't find the gimbal or the camera

Your computer asks for Bluetooth and camera access the first time FollowCam uses them. If you clicked **Don't Allow** on a Mac, open **System Settings › Privacy & Security**, choose **Bluetooth** (or **Camera**), turn on **FollowCam**, then quit and reopen FollowCam. Make sure the gimbal is on and in range.

### It still can't connect to the gimbal

Close the DJI Ronin app on your phone and on this computer. The gimbal talks to one app at a time.

### Windows says "Windows protected your PC"

The installer isn't signed yet. Click **More info**, then **Run anyway**.

### The picture freezes or the gimbal drops during a service

Keep the laptop awake and plugged in. FollowCam asks the computer not to sleep while it is open. On a MacBook, keep the lid open.

## Updates

FollowCam checks this page for a newer version when it opens, and tells you if there is one. It never installs anything by itself.

## Licence

FollowCam is free to use. All rights reserved. Third-party components are listed in THIRD_PARTY_LICENSES.md inside the app.

## Problems

To report a problem, contact the person who gave you FollowCam.
