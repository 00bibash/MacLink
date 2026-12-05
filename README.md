# MacLink

Send files and clipboard text between your Mac and your Android phone over your own Wi-Fi.
No cloud, no account, nothing uploaded: the two devices talk directly, encrypted, on your local network.

- **Files, both ways.** Drop files on the Mac's menu, or share them from any Android app. Big files resume if Wi-Fi drops.
- **Copy on the Mac, paste on the phone.** Text you copy on the Mac lands on the phone's clipboard.
- **Text from the phone.** Select text, tap Share, then MacLink. Android doesn't let apps read the clipboard in the background, so this step is manual.
- **History.** Recent transfers with their speed; pin text you want to keep.

Password managers' copies are never sent.

## Download

Get the latest `MacLink-<version>.apk` and `MacLink-<version>.dmg` from [Releases](https://github.com/00bibash/MacLink/releases/latest).
`SHA256SUMS.txt` lists their checksums.

Needs Android 8 or later, and macOS 13 (Ventura) or later on Apple Silicon or Intel.

## Install on Android

1. Open the `.apk` on the phone.
2. If Android asks, allow your browser or file manager to install unknown apps, then tap **Install**.
3. Open MacLink and allow notifications, so it can tell you when files arrive.
4. When asked, let MacLink run in the background. It keeps the connection to your Mac open.

## Install on the Mac

1. Open the `.dmg` and drag **MacLink** to **Applications**.
2. Open MacLink from Applications. macOS says it can't check the app, because it isn't notarized by Apple yet.
3. Open **System Settings › Privacy & Security**, scroll down and choose **Open Anyway** next to MacLink, then confirm.
4. When asked, allow MacLink to find devices on your local network.

MacLink lives in the menu bar. Click its icon to open it; click again or press Esc to close it.

## Pair

1. On the Mac, open MacLink and choose **Pair a phone**. A QR code appears.
2. On the phone, tap **Pair with a Mac** and point the camera at the code.

Pairing happens once. After that the two find each other whenever they're on the same Wi-Fi.

## Privacy

- Everything stays on your local network. MacLink has no servers.
- Connections are encrypted (TLS), and each device only talks to the one it paired with.
- Clipboard text in history stays in memory unless you pin it.
- Once a day each app asks this page whether a newer version is out. Nothing about you or your files is sent.

## Updates

When a new version is out, MacLink shows "MacLink x.y.z is available" with a Download link. Install it over the old one; your pairing and history stay.
