# FollowCam user guide

FollowCam keeps a speaker in frame. It watches the camera picture, finds the people on stage, and steers a DJI RS gimbal over Bluetooth so the camera follows whoever you click. You supervise: click the speaker, and step in with the joystick or STOP when you need to.

This guide covers version 0.3.0 and later.

**Contents**

1. [What you need](#1-what-you-need)
2. [Install](#2-install)
3. [First-run setup](#3-first-run-setup)
4. [Before each service](#4-before-each-service)
5. [The live screen](#5-the-live-screen)
6. [Following someone](#6-following-someone)
7. [Steering by hand](#7-steering-by-hand)
8. [STOP](#8-stop)
9. [When something goes wrong](#9-when-something-goes-wrong)
10. [Profiles](#10-profiles)
11. [Tuning](#11-tuning)
12. [Logs](#12-logs)
13. [Keyboard shortcuts](#13-keyboard-shortcuts)
14. [Updates](#14-updates)
15. [Privacy](#15-privacy)

---

## 1. What you need

- **A laptop.** A Mac with Apple Silicon (M1 or newer), or a 64-bit Windows 10/11 PC with Bluetooth.
- **A DJI RS 4 gimbal**, balanced, with the camera mounted upright on a tripod.
- **An HDMI capture card** (USB, no drivers needed) to bring the camera picture into the laptop. Use an HDMI splitter so the livestream gets its own copy of the picture; FollowCam never sits in the program feed.
- **Bluetooth on** for the laptop, and the **DJI Ronin app closed** on any phone nearby. The gimbal talks to one app at a time.

## 2. Install

Download the latest version from [Releases](../../releases/latest).

- **Mac:** open `FollowCam-<version>.dmg` and drag FollowCam to Applications. The first time you open it, macOS blocks it because the app isn't notarized yet. See [The Mac won't open FollowCam](README.md#the-mac-wont-open-followcam) in the FAQ.
- **Windows:** run `FollowCam-<version>-Setup.exe`. If SmartScreen appears, click **More info › Run anyway**.

The first time FollowCam uses them, your computer asks for **Bluetooth** and **camera** access. Click **Allow** for both.

## 3. First-run setup

FollowCam opens on **Set up this laptop** each time it starts. Once the laptop is set up, click **Finish later** (top right) to skip straight to Connections.

### Step 1: Camera feed

Pick the capture card under **Capture device**. You should see the camera picture. If not, check the camera is on and its HDMI cable is in the capture card, then click **Look again**.

### Step 2: Connect gimbal

Switch the gimbal on, keep it within about 10 m, and click **Connect**. FollowCam searches over Bluetooth, connects, and remembers this gimbal for next time.

### Step 3: Test and set limits

1. **Calibrate.** Click **Calibrate**. FollowCam moves the camera a little left, right, up and down to learn how the gimbal and lens respond. It takes about 15 seconds. Keep the stage lights on so the picture has detail. Afterwards you'll see a line like *Pan ✓ · Tilt ✓ · delay 85 ms · lens 12.1°*.
2. **Set the limits.** Steer with the joystick or the arrow keys to the furthest left the camera should ever point and click **Set** next to *Left edge*. Do the same for right, top and bottom. FollowCam will never steer past these, so the camera never points at the ceiling or the congregation.
3. Click **Finish setup**.

Limits are shared by every profile. Press **Esc** at any time to stop the gimbal moving.

> **Changed the zoom?** Calibration is tied to the zoom it was done at. After zooming in or out, run **Calibrate again** from Settings › Tuning.

## 4. Before each service

1. Switch the gimbal and the camera on.
2. Open FollowCam. Click **Finish later** to go to **Connections**.
3. Wait for the **systems check** to tick: *Gimbal connected* and *Camera feed live*.
4. Pick the profile you need on the live screen (for example **Worship** or **Sermon**).
5. Click **Go live**. It unlocks when every check passes.

While FollowCam is open it keeps the laptop awake. On a MacBook, keep the lid open and the charger plugged in.

## 5. The live screen

| Area | What it shows |
| --- | --- |
| **Badge** (top left) | The state, in a colour you can read from across the room. The thin strip along the top of the window is the same colour. |
| **Subject** | Who FollowCam is following, for example **P1**. |
| **Gimbal · Camera** | Connection lights. Click them to open Connections. |
| **Banner** (above the picture) | A hint, or what needs your attention. FollowCam never pops up a dialog during a service. |
| **Picture** | The camera feed, with an outline and an ID (P1, P2…) on each person. |
| **Control panel** (right) | Mode (Auto / Manual), joystick, speed, Recenter, Undo switch, profiles, and **STOP** at the bottom. |

**Badge states**

| Badge | Colour | Meaning | What to do |
| --- | --- | --- | --- |
| READY | grey | Not following anyone | Click the speaker |
| FOLLOWING | green | Following the locked person | Nothing |
| SEARCHING | amber | Lost sight of them; holding still and looking | Usually nothing; click them if you can see them |
| LOST | red | Couldn't find them in time; holding still | Click the speaker, or steer by hand |
| MANUAL | blue | You are steering | Let go to hand back to Auto |
| STOPPED | red | STOP was pressed; holding still | Click a Resume button |
| NO GIMBAL / NO CAMERA | red | A connection dropped | See the banner |

## 6. Following someone

- **Follow:** click a person in the picture. The outline turns green and the camera eases toward them.
- **Switch:** click someone else. The camera pans smoothly. Clicked by mistake? Click **Back to P1** in the banner or press **⌘Z** (Mac) / **Ctrl+Z** (Windows) within 10 seconds.
- **Stop following:** click the person you're following again, or press **Space**. The camera stops and holds.
- **Keyboard:** **Tab** follows the next person, left to right. **Space** follows the person under the mouse pointer.

FollowCam doesn't move for small movements like gestures or swaying. It waits until the speaker moves further, then eases into the move and out of it. On a busy stage, the **Worship** profile only outlines people near the person you're following.

**Framing guide:** tick **Framing guide** under the picture (or press **G**) to see where FollowCam holds the speaker's head and how far they can move before the camera follows. **Shift + arrow keys** nudge that target point while following.

## 7. Steering by hand

- **Press and hold** a joystick arrow, drag the joystick knob, or hold the **arrow keys**. Tracking pauses at once; the badge turns blue and the outline turns dashed.
- **Let go**, and FollowCam goes back to following after a short countdown (1.5 seconds by default). Click **Stay manual** to cancel the countdown.
- **Click empty space** in the picture to aim the camera there. FollowCam stays in Manual until you click someone.
- **Speed** sets how fast the joystick moves the camera, as a share of the picture per second, so it feels the same at any zoom.
- **Recenter** (or **R**) points the gimbal back to its own centre.

## 8. STOP

Click **STOP** or press **Esc** whenever something looks wrong. The gimbal brakes and holds within half a second, and clicks on people are ignored.

To carry on, click **Resume following P1** (or press **Enter**), or **Resume by hand** to steer yourself.

If FollowCam itself freezes or closes, the gimbal stops by itself within a moment: it only moves while FollowCam keeps telling it to.

## 9. When something goes wrong

| What you see | What it means | What to do |
| --- | --- | --- |
| **SEARCHING** | The speaker walked behind something or someone. The camera holds still. | Usually nothing: FollowCam picks them up again when they reappear. Click them if you can see them. |
| **LOST** | They didn't come back within the search time (5 s by default). | Click the speaker to follow again, or **Steer by hand**. If they come back on their own, FollowCam follows them again by itself. |
| **NO GIMBAL** | The Bluetooth link dropped (gimbal off, out of range, flat battery). | FollowCam reconnects by itself and carries on. If it doesn't, check the gimbal is on and in range, then click **Reconnect**. |
| **NO CAMERA** | No picture from the capture card. The last frame stays on screen, dimmed. | Check the HDMI cable into the capture card, then click **Retry**. |
| Note on Connections: *FollowCam closed unexpectedly* | The laptop slept or FollowCam crashed. Your profile was restored. | Run **Check again**, then **Go live**. |

## 10. Profiles

Profiles are settings for each part of the service. Switch on the live screen with one click, or press **P**, without interrupting tracking.

In **Settings › Profiles** you can add, rename, duplicate and delete profiles. Each profile has:

- **Framing:** chest-up, waist-up or full body. This sets where FollowCam holds the head in the shot. Zoom stays on the lens.
- **Tracking feel:** calm, standard or responsive.
- **Outlines:** everyone, or only people near the person you're following.
- **Use when FollowCam opens:** the profile it starts with.

## 11. Tuning

**Settings › Tuning** fine-tunes how the camera moves for the active profile. Changes apply straight away, and tracking keeps running while settings are open.

| Setting | What it does |
| --- | --- |
| Deadzone | How far the speaker can move before the camera follows |
| Max speed | The fastest the camera will ever pan |
| Smoothing | How gently moves start and stop |
| Return to Auto | How long to wait after you let go of the joystick |
| Search time | How long to look before giving up |

Values you've changed from the default are shown in amber. **Undo** puts back what you changed since opening Tuning; **Reset to defaults** restores everything. **Calibrate again** is at the bottom, for after a zoom change.

## 12. Logs

**Settings › Logs** shows what happened during the service: who was followed, switches, losses, take-overs, STOP presses and connection drops. Choose **Problems only** to see just the warnings. **Save log file** saves a copy to your Downloads folder so you can send it to whoever looks after FollowCam.

Connections also shows how fast person detection runs on this laptop. If it says **may lag**, tracking can be slow to react on this computer.

## 13. Keyboard shortcuts

| Key | Action |
| --- | --- |
| **Space** | Follow the person under the pointer, or stop following |
| **Tab** | Follow the next person, left to right |
| **← ↑ → ↓** | Steer by hand |
| **Shift + arrows** | Nudge the framing while following |
| **⌘Z / Ctrl+Z** | Undo the last switch |
| **R** | Recenter the gimbal |
| **P** | Switch to the next profile |
| **G** | Show or hide the framing guide |
| **F** | Full screen: picture, badge and STOP only |
| **Enter** | Resume (only while stopped) |
| **Esc** | STOP |
| **⌘, / Ctrl+,** | Open settings (live keeps running) |

## 14. Updates

When FollowCam opens, it checks this page for a newer version (at most once a day, never during a service). If there is one, a note appears on Connections: click **Download** to open the release page, then install it as in [Install](#2-install). FollowCam never installs anything by itself.

The **Guide** page in the app shows your version and has a switch to turn the check off, plus **Check now**.

## 15. Privacy

- Everything runs on the laptop. The camera picture never leaves it, and nothing is recorded.
- FollowCam recognises people by their appearance only while it is open. It doesn't recognise faces, and it forgets everyone when it closes.
- The only time FollowCam contacts the internet is the update check when it opens, which you can turn off.
