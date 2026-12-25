<p align="center">
  <img src="images/icon.png" width="112" alt="MacLink icon">
</p>

<h1 align="center">MacLink</h1>

<p align="center">
  <b>Quick sharing between your Mac and your Android phone.</b><br>
  Files and clipboard text, straight across your own Wi-Fi. No cloud, no account, no cables.
</p>

<p align="center">
  <a href="https://github.com/00bibash/MacLink/releases/latest"><img src="https://img.shields.io/badge/Download_for_Mac-.dmg-2F6F6A?style=for-the-badge&logo=apple&logoColor=white" alt="Download for Mac" height="44"></a>
  &nbsp;
  <a href="https://github.com/00bibash/MacLink/releases/latest"><img src="https://img.shields.io/badge/Download_for_Android-.apk-2F6F6A?style=for-the-badge&logo=android&logoColor=white" alt="Download for Android" height="44"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-13%2B-1C2B33" alt="macOS 13 or later">
  <img src="https://img.shields.io/badge/Android-8%2B-1C2B33" alt="Android 8 or later">
  <img src="https://img.shields.io/badge/price-free-1C2B33" alt="Free">
  <img src="https://img.shields.io/github/downloads/00bibash/MacLink/total?color=2F6F6A" alt="Downloads">
</p>

<p align="center">
  <img src="images/mac-menu.png" width="300" alt="MacLink in the Mac menu bar, sending a file to the phone">
  &nbsp;&nbsp;
  <img src="images/android-home.png" width="250" alt="MacLink on Android, connected to a MacBook Air">
</p>

## What it does

| | |
|---|---|
| **Send files both ways** | Drop files on the open MacLink menu on the Mac, or share them from any Android app. Photos, videos, PDFs, anything. Big files resume if Wi-Fi drops. |
| **Copy on the Mac, paste on the phone** | Text you copy on the Mac lands on the phone's clipboard automatically. Turn it off with one switch. |
| **Send text from the phone** | Select text in any app, tap **Share**, then **MacLink**. It's on the Mac's clipboard right away. |
| **Images ready to paste** | Photos and screenshots you send land on the other device's clipboard too, so you can paste them straight away. |
| **Transfer history** | See what came and went, with size and speed. Tap to open a file or copy text again. |
| **Pin text** | Pin a copied link or note to keep it in history. Everything else is cleared when you choose. |
| **Finds each other** | Pair once. After that, the two connect by themselves whenever they're on the same Wi-Fi. |
| **Notifications** | Get told when files arrive, with a button to show them. The Mac also tells you when text from the phone is ready to paste. |
| **Light and dark** | The Android app follows your phone's theme. |

<p align="center">
  <img src="images/android-share.png" width="250" alt="Sharing selected text from Android to the Mac">
  &nbsp;&nbsp;
  <img src="images/android-dark.png" width="250" alt="MacLink on Android in dark mode">
</p>
<p align="center"><sub>Share text from any app in one tap &nbsp;·&nbsp; Dark mode follows your phone</sub></p>

## Private by design

- **Your network only.** The Mac and phone talk directly. MacLink has no servers and nothing is uploaded.
- **Encrypted.** Every connection uses TLS, and each device only talks to the one it was paired with.
- **Password managers respected.** Passwords copied from a password manager are never sent to the phone.
- **Clipboard stays in memory.** Copied text in history isn't written to disk unless you pin it.
- **One small check a day.** Each app asks this page whether a newer version is out. Nothing about you or your files is sent.

## Download

<p>
  <a href="https://github.com/00bibash/MacLink/releases/latest"><img src="https://img.shields.io/badge/Get_the_latest_release-2F6F6A?style=for-the-badge&logo=github&logoColor=white" alt="Get the latest release" height="36"></a>
</p>

Open the latest release and download the file for your device from **Assets**:

| Device | File | Needs |
|---|---|---|
| Android phone | `MacLink-<version>.apk` | Android 8 or later |
| Mac | `MacLink-<version>.dmg` | macOS 13 (Ventura) or later, Apple Silicon or Intel |

`SHA256SUMS.txt` lists the checksums if you want to check the downloads.

## Set up in three steps

### 1. Install on the Mac

1. Open the `.dmg` and drag **MacLink** to **Applications**.
2. Open MacLink from Applications. macOS says it can't check the app, because it isn't notarized by Apple yet.
3. Open **System Settings › Privacy & Security**, scroll down, choose **Open Anyway** next to MacLink, then confirm.
4. When asked, allow MacLink to find devices on your local network.

MacLink lives in the menu bar. Click its icon to open it; click again or press Esc to close it.

### 2. Install on Android

1. Open the `.apk` on the phone.
2. If Android asks, allow your browser or file manager to install unknown apps, then tap **Install**.
3. Open MacLink and allow notifications, so it can tell you when files arrive.
4. When asked, let MacLink run in the background. It keeps the connection to your Mac open.

### 3. Pair

<p align="center">
  <img src="images/mac-pair.png" width="560" alt="The Mac's pairing window with a QR code">
</p>

1. On the Mac, open MacLink and choose **Pair a phone**. A QR code appears.
2. On the phone, tap **Pair with a Mac** and point the camera at the code.

That's it. Pairing happens once.

## Everyday use

- **Mac to phone:** drag files onto the open MacLink menu, or click **choose files**. Files land in `Downloads/MacLink` on the phone.
- **Phone to Mac:** in any app, tap **Share › MacLink**. Files land in `Downloads/MacLink` on the Mac.
- **Clipboard to the phone:** just copy on the Mac.
- **Clipboard to the Mac:** select text, tap **Share › MacLink**. Android doesn't let apps read the clipboard in the background, so this step is manual.

## Updates

When a new version is out, MacLink shows "MacLink x.y.z is available" with a Download link. Install it over the old one; your pairing and history stay.

## Questions

**Does it work without Wi-Fi?** No. Both devices need to be on the same network.

**Does it work over the internet?** No, by design. Nothing leaves your local network.

**Why isn't it on the Play Store or Mac App Store?** MacLink is distributed only here, on GitHub Releases.

**Found a problem?** [Open an issue](https://github.com/00bibash/MacLink/issues).
