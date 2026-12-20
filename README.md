# Mobile Mouse

**Control your Windows PC from your phone over Wi-Fi.** Free, local, no account, no internet needed.

This repository only hosts the **ready-to-install builds**. The source code is kept private.

---

## ⬇️ Download

### 🖥️ Windows — Mobile Mouse Setup `v1.4.2`
[Download MobileMouse-Setup-1.4.2.exe](https://github.com/wic689/MobileMouse-Releases/releases/latest/download/MobileMouse-Setup-1.4.2.exe)

- Installs for the current user (no admin password needed) to `%LOCALAPPDATA%\Programs\MobileMouse`
- Node.js is bundled inside — nothing else to install
- Creates a **Desktop shortcut**, a **Start Menu shortcut**, an optional **"Start with Windows"** task and an **Uninstaller**
- Windows SmartScreen may warn because the app is not code-signed: click **More info → Run anyway**

### 📱 Android — Mobile Mouse APK `v1.4.2`
[Download MobileMouse-Android-v1.4.2.apk](https://github.com/wic689/MobileMouse-Releases/releases/latest/download/MobileMouse-Android-v1.4.2.apk)

- Android 8.0+ (apk signed v2 + v3)
- On the phone: open the downloaded APK → allow **"Install unknown apps"** for the browser → **Install**
- iPhone / iPad: no install needed — scan the QR code in the PC window with the camera and use **Share → Add to Home Screen** (Safari web app)

---

## 🚀 How to connect

1. Install **Mobile Mouse** on the PC and open it (it lives in the system tray, bottom-right).
2. Make sure the **phone and the PC are on the same Wi-Fi**.
3. On the phone, open the **Mobile Mouse** app and type:
   - the **PC IP address** shown in the PC window (e.g. `192.168.8.103`)
   - the **Connection code (PIN)** shown in the PC window
4. Tap **Connect** — done. Next time the app opens it connects automatically (no PIN needed).

You can also scan the QR code in the PC window with the phone camera to open the web version instantly.

> **Using a VPN on the phone?** (e.g. NetMod) — enable **"Bypass LAN route (VPN)"** in the VPN app, or turn the VPN off while using Mobile Mouse.
> **Using a VPN on the PC?** Turn off "Kill switch / Block LAN", or disconnect the VPN briefly.

---

## ✨ Features

- 🖱 **Touchpad** — 1-finger drag to move, tap to click, 2-finger tap = right click, 2-finger drag = scroll
- 🖲️ **Mouse keys** — left / middle / right click, scroll, arrows, Enter, Esc, Tab, Backspace, Home, End, PgUp, PgDn, Ctrl+C/V/Z/A
- ⌨️ **Keys** — type text (Sinhala / emoji supported), editing keys, navigation keys, Windows keys, media keys
- 🔊 **Sound** — PC volume slider, mute, media controls, and a separate **browser volume** slider + browser shortcuts (F5, F11, new/close tab, address bar, back/forward, seek)
- 📋 **Clipboard** — read the PC clipboard, put text on it, paste on PC, type text on PC
- ⏻ **Power** — lock, sleep, sign out, restart, shut down, cancel shutdown
- ⚙️ **Phone settings** — tracking speed, scrolling speed, natural scrolling, tap to click, left-handed mode, vibration, keep screen on, portrait lock, volume buttons, auto-reconnect, remember PIN
- 🌐 **Languages** — English + සිංහල
- 🔒 **Local only** — works on your Wi-Fi; random PIN + paired-device token, brute-force lockout

---

## 🗂️ Release files

| File | Platform | Size |
|---|---|---|
| `MobileMouse-Setup-1.4.2.exe` | Windows 10 / 11 (x64) | 26.8 MB |
| `MobileMouse-Android-v1.4.2.apk` | Android 8.0+ | 20.6 KB |

### SHA-256 checksums (v1.4.2)

```
c903a279bc1394325c747e9b2224bc24b86779d0e1d9e5710fe2529443d67dc7  MobileMouse-Setup-1.4.2.exe
3b03065c30d55c65f5d01edd1bde5aea9fb58aec30b438b623fa4f09cae767b5  MobileMouse-Android-v1.4.2.apk
```

---

## 🧹 Uninstall (Windows)

Open **Settings → Apps → Installed apps → Mobile Mouse → Uninstall**, or run `unins000.exe` from the install folder.

---

## 📄 Notes

- Mobile Mouse works only on your local network (LAN / Wi-Fi). It does not send your data to any server.
- The connection PIN changes every time the PC app restarts. Paired phones keep working without the new PIN.
- Antivirus / SmartScreen warnings can appear for unsigned indie apps — the builds here are the official ones from this repository.
