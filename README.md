# Android Mirror for macOS

**English** · [Tiếng Việt](README.vi.md)

See and control your Android phones from your Mac: screen, keyboard, mouse and sound, over a USB cable or your local Wi-Fi.

- Mirror up to **4 phones at the same time**, each in its own window
- Pair over **Wi-Fi with a code**, or plug in a **USB cable**
- **Nothing is installed on the phone**: no root, no account, no cloud
- Optional: **turn the phone screen off** while mirroring to save battery
- English and Tiếng Việt interface

| | |
|---|---|
| Version | 0.1.0 |
| Mac | macOS 14 Sonoma or later, Apple silicon **and** Intel (universal app) |
| Phone | Android 11 or later (tested on Galaxy S25+ / Android 17 and Galaxy A50 / Android 11) |
| Developer | Loc Pham Quang |

---

## Contents

1. [Download](#1-download)
2. [Install: choose DMG or PKG](#2-install)
3. [First launch: allow the app in macOS](#3-first-launch-allow-the-app-in-macos)
4. [Install the Android tools (one click)](#4-install-the-android-tools-one-click)
5. [Prepare your phone](#5-prepare-your-phone)
6. [Connect the phone](#6-connect-the-phone)
7. [Mirror and control](#7-mirror-and-control)
8. [Settings](#8-settings)
9. [Troubleshooting](#9-troubleshooting)
10. [Uninstall](#10-uninstall)
11. [Privacy and security](#11-privacy-and-security)

---

## 1. Download

| File | Use it if… |
|---|---|
| [`AndroidMirror-0.1.0.dmg`](AndroidMirror-0.1.0.dmg) | you like the classic “drag to Applications” install |
| [`AndroidMirror-0.1.0.pkg`](AndroidMirror-0.1.0.pkg) | you prefer a guided installer |

Both contain the same app. To check that a download isn't corrupted, compare its SHA-256 with [`SHA256SUMS.txt`](SHA256SUMS.txt):

```sh
shasum -a 256 AndroidMirror-0.1.0.dmg AndroidMirror-0.1.0.pkg
```

---

## 2. Install

### Option A: DMG (drag and drop)

1. Double-click **AndroidMirror-0.1.0.dmg**. A window opens.
2. Drag **Android Mirror** onto the **Applications** folder.
3. Eject the “Android Mirror” disk (Finder sidebar › ⏏).

![DMG window](images/01-dmg-window.png)

### Option B: PKG (guided installer)

1. Double-click **AndroidMirror-0.1.0.pkg**.
2. **Introduction**: what the app does. Click **Continue**.

   ![Welcome](images/02-pkg-welcome.png)

3. **Read Me**: requirements and how to set up the phone. Click **Continue**.

   ![Read Me](images/03-pkg-readme.png)

4. **License**: read it and click **Continue**, then **Agree**.

   ![License](images/04-pkg-license.png)
   ![Agree](images/05-pkg-agree.png)

5. **Installation Type**: click **Install**. The app goes into **/Applications**.

   ![Installation type](images/06-pkg-install-type.png)

6. macOS asks for **Touch ID or your password**. This is macOS's normal step for installing an app for all users.

   ![Password](images/07-pkg-password.png)

7. When the Summary says the installation was successful, click **Close**.

---

## 3. First launch: allow the app in macOS

This build is signed **ad-hoc** and is not notarized by Apple yet, so the first time you open it macOS shows a warning. You only do this **once**.

1. Open **Applications › Android Mirror**. macOS says *“Android Mirror” Not Opened*. Click **Done**.

   ![Not opened](images/08-gatekeeper-blocked.png)

2. Open **System Settings › Privacy & Security**, scroll down to **Security**, then click **Open Anyway** next to *“Android Mirror” was blocked*.

   ![Open Anyway](images/09-open-anyway.png)

3. Click **Open Anyway** again, then confirm with **Touch ID or your password**.

   ![Confirm](images/10-open-anyway-confirm.png)
   ![Password](images/11-open-anyway-password.png)

4. When macOS asks to let Android Mirror **find devices on your local network**, click **Allow**. This permission is needed for Wi-Fi phones.

---

## 4. Install the Android tools (one click)

Android Mirror talks to phones through Google's **Android Platform Tools (adb)**. If your Mac doesn't have them yet, the app tells you and installs them for you. You don't need Terminal or Homebrew.

1. On first launch you see **One more step: Android tools**, with what the tools are for and that nothing is installed on the phone. Click **Install for Me**.

   ![Tools setup](images/12-tools-setup.png)

2. Read the confirmation, then click **Download and Install**.

   ![Confirm](images/13-tools-confirm.png)

3. The app downloads about 16 MB from **dl.google.com**, checks that the files are **signed by Google**, and installs them in its own folder. No administrator password is needed.

   ![Downloading](images/14-tools-progress.png)

4. Done. The window switches to your phone list.

   ![Done](images/15-tools-done.png)

> If you already have adb (Android Studio or Homebrew), the app uses it and skips this step.
> **Other ways** on the same screen gives you a Homebrew command, **Choose adb…** and **Check Again**.

---

## 5. Prepare your phone

You do this once per phone. The steps below use Samsung menu names. Other brands use similar names.

1. **Turn on Developer options**: **Settings › About phone › Software information**, then tap **Build number** **7 times**. Enter your PIN if asked.

   <img src="images/20-phone-build-number.png" width="300" alt="Build number">

2. **Turn on debugging**: **Settings › Developer options**, then turn on:
   - **USB debugging** to connect with a cable
   - **Wireless debugging** to connect over Wi-Fi (the phone and the Mac must be on the same Wi-Fi network)

   <img src="images/21-phone-developer-options.png" width="300" alt="Developer options">

> **Samsung:** if **Auto Blocker** is on (Settings › Security and privacy), USB debugging is blocked. Android Mirror never changes your phone's security settings. Turn it off yourself if you choose to.

---

## 6. Connect the phone

Click **+ (Add Phone)** in the toolbar. There are two ways.

### USB cable (easiest)

1. Plug the phone into the Mac.
2. On the phone, tap **Allow** in *Allow USB debugging?* You can tick *Always allow from this computer*.
3. The checklist turns green (**Phone is ready**). Click **Done: show my phones**.

![Add Phone via USB](images/16-add-phone-usb.png)

### Wi-Fi (no cable)

1. On the phone: **Developer options › Wireless debugging** (tap the words, not the switch) **› Pair device with pairing code**.

   <img src="images/22-phone-wireless-debugging.png" width="300" alt="Wireless debugging">

2. The phone shows a **6-digit code** and an **IP address & Port**.

   <img src="images/23-phone-pairing-code.png" width="300" alt="Pairing code">

3. In Android Mirror › **Add Phone › Wi-Fi**, under **Pair a new phone**, type the **IP address & Port** and the **code** exactly as shown, then click **Pair**. Keep the phone's dialog open until it finishes.

   ![Add Phone via Wi-Fi](images/17-add-phone-wifi.png)

4. After pairing, the app finds the connection port itself and the phone appears in the list. Next time, just click **Reconnect**.

> Tip: if the phone is plugged in by USB and Wireless debugging is on, choose **⋯ › Connect over Wi-Fi Too** on its card. After that you can unplug the cable.

---

## 7. Mirror and control

Click **Mirror** on a phone card. The phone opens in its own window.

<img src="images/24-mirror-window.png" width="420" alt="Mirror window">

| Action | How |
|---|---|
| Tap / swipe | click / drag with the mouse or trackpad |
| Scroll | mouse wheel or two-finger scroll |
| Type | your Mac keyboard |
| Back | **⌘B**, right-click or **Esc** |
| Home | **⌘⇧H** or middle-click |
| Recent apps | **⌘⇧S** |
| Volume | **⌘↑ / ⌘↓** |
| Paste from Mac | **⌘V** (turn on *Clipboard & Unicode typing* in Settings › Input) |
| More | **⋯** menu: Notifications, Rotate, Power, **Turn Phone Screen Off / On** |

- You can mirror up to **4 phones** at once. Keyboard and mouse go to the window in front.
- With **Turn phone screen off**, the phone's own screen stays black (to save battery) while you keep using it from the Mac. If the phone falls asleep, click in the window to wake it. Pressing the phone's power button gives the phone its screen back.
- **Rotate** works in apps that can turn sideways (YouTube, Chrome, Gallery). Samsung's Home screen stays in portrait.

---

## 8. Settings

Open **Android Mirror › Settings…** (**⌘,**).

| Tab | What you can change |
|---|---|
| **Connection** | which adb is used, auto-reconnect if Wi-Fi drops |
| **Video & Audio** | quality (Data Saver / Balanced / High), phone sound on the Mac, turn phone screen off, keep awake while plugged in |
| **Input** | Clipboard & Unicode typing (needed for accented text such as Vietnamese), keyboard shortcuts |
| **Privacy** | how to revoke this Mac's access on the phone |
| **Diagnostics** | logs to copy when reporting a problem |
| **About** | version and credits |

![Video & Audio](images/25-settings-video.png)
![Input](images/26-settings-input.png)
![Connection](images/27-settings-connection.png)
![About](images/28-settings-about.png)

The language (English / Tiếng Việt) is in the **🌐** menu of the main window and changes instantly.

---

## 9. Troubleshooting

| Problem | Fix |
|---|---|
| *“Android Mirror” Not Opened* | See [step 3](#3-first-launch-allow-the-app-in-macos): **Open Anyway** in Privacy & Security |
| **“No route to host”** when pairing or connecting over Wi-Fi | **System Settings › Privacy & Security › Local Network**, turn on **Android Mirror**, then quit and reopen the app |
| Pairing says *connection refused* | The phone's pairing dialog closed (screen locked or code expired). Open **Pair device with pairing code** again and type the new code |
| Phone not listed over USB | Unlock the phone, check **USB debugging** is on, tap **Allow** on the phone; on Samsung check **Auto Blocker** |
| Vietnamese / accented text isn't typed | Turn on **Settings › Input › Clipboard & Unicode typing** |
| Rotate does nothing | The app on the phone is portrait-only (e.g. Samsung Home); open an app that can rotate |
| Black areas in some apps | Banking / DRM apps block screen capture; this is an Android protection |
| Anything else | **Settings › Diagnostics › Copy Diagnostics** and include it in your report |

---

## 10. Uninstall

1. Quit Android Mirror and drag **/Applications/Android Mirror.app** to the Trash.
2. Optional: delete the Android tools that the app installed: `~/Library/Application Support/Android Mirror`.
3. On each phone: **Developer options › Revoke USB debugging authorizations**, and **Wireless debugging › Paired devices › Forget**. You can also simply turn **Developer options** off.

---

## 11. Privacy and security

- Everything stays on your Mac and your local network. **No account, no cloud, no analytics.**
- Screen, sound and clipboard are **never recorded or uploaded**. The clipboard is off by default.
- The only internet request is the one-time Android tools download, and only after you click **Install for Me**. It comes from Google and is checked against Google's signature.
- Developer debugging gives the Mac broad access to a phone. **Only add phones you own**, and revoke access whenever you want (see [Uninstall](#10-uninstall)).
- Android Mirror includes **scrcpy-server 5.0.1** (© Genymobile / Romain Vimont, Apache License 2.0).

---

© 2026 Loc Pham Quang. All rights reserved.
