# FollowCam

FollowCam keeps a speaker in frame. It watches a camera feed, finds the people on stage, and steers a DJI RS gimbal over Bluetooth so the camera follows whoever you pick. An operator clicks the speaker, and can take over with the joystick at any time.

This repository only holds the downloads. Get them from [Releases](../../releases/latest).

## Download

| Computer | File |
| --- | --- |
| Mac (Apple Silicon) | `FollowCam-<version>.dmg` |
| Windows 10/11, 64-bit | `FollowCam-<version>-Setup.exe` |

On a Mac, open the .dmg and drag FollowCam to Applications. On Windows, run the Setup .exe.

## First launch

The apps are not signed yet, so your computer will warn you the first time.

- **macOS:** open FollowCam once, then go to System Settings › Privacy & Security, scroll down and click **Open Anyway** next to FollowCam.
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

**FollowCam can't find the gimbal.** Allow Bluetooth for FollowCam when your computer asks. On a Mac you can change this in System Settings › Privacy & Security › Bluetooth. Make sure the gimbal is on and in range.

**It still can't connect.** Close the DJI Ronin app on your phone and on this computer. The gimbal talks to one app at a time.

**The picture freezes or the gimbal drops during a service.** Keep the laptop awake and plugged in. FollowCam asks the computer not to sleep while it is open. On a MacBook, keep the lid open.

## Updates

FollowCam checks this page for a newer version when it opens, and tells you if there is one. It never installs anything by itself.

## Licence

FollowCam is free to use. All rights reserved. Third-party components are listed in THIRD_PARTY_LICENSES.md inside the app.

## Problems

To report a problem, contact the person who gave you FollowCam.
