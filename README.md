<p align="center">
  <img src="assets/logo.png" width="84" alt="DirectLink Logo" />
</p>

# DirectLink

Local-first device bridge between Windows 10/11 and Android, built as a fast, private alternative to Microsoft Phone Link.

If you have used Phone Link regularly, you have probably hit the same issues: dropped connections, delayed OTP notifications, and unnecessary cloud routing when two devices sit right next to each other. DirectLink talks directly between your phone and laptop over self-signed TLS (`:47890`) with SHA-256 certificate pinning and mDNS auto-discovery. When you switch to cellular data or step away from home Wi-Fi, an encrypted reverse tunnel and sideband wakeup keep live screen access, notifications, and PC lock controls working without a Microsoft account or third-party cloud storage.

Prebuilt Windows and Android binaries are available under [GitHub Releases](https://github.com/R0hanG0yal/directconnect/releases). The source code is closed-source.

---

## Architecture

```text
+---------------------------+                          +----------------------------------+
|    Android Companion      |    1. Fast Path (LAN)    |       Windows Desktop App        |
|  Kotlin + Jetpack Compose | -----------------------> |  Electron + React + TypeScript   |
|                           |  WSS :47890 (Pinned TLS) |                                  |
|  - Foreground Service     |                          |  - Local HTTPS / WSS Server      |
|  - NotificationListener   |    2. Away Path (4G/5G)  |  - Loopback HTTP Bridge          |
|  - AccessibilityService   | -----------------------> |  - Adaptive Remote Tunnel        |
|  - MediaProjection        |  Public WSS -> Tunnel    |      (cloudflared / OpenSSH)     |
|  - NsdManager + OkHttp    |                          |  - Win32 GDI Screen Capturer     |
+-------------+-------------+                          +----------------+-----------------+
              ^                                                         |
              |        3. Sideband Boot / Unlock Wakeup                 |
              +---------------- Private ntfy.sh Topic <-----------------+
```

### Design Overview

1. **Same Network (Wi-Fi / Hotspot / Tailscale)**
   - Windows generates an RSA-2048 X.509 certificate locally on first launch and encodes its SHA-256 fingerprint into the pairing QR code.
   - Android validates and pins that fingerprint (QR pinning or Trust-On-First-Use for manual PIN entry).
   - Signaling travels over WebSocket (`TCP_NODELAY`), live video frames travel over a binary socket protocol (`0x01` phone -> PC, `0x02` PC -> phone), and files/media stream over authenticated local HTTPS.

2. **Separate Networks (Mobile Data <-> Restricted Wi-Fi)**
   - When remote access is enabled, Windows binds an internal loopback HTTP listener (`127.0.0.1`) exclusively for tunnel forwarding.
   - DirectLink probes whether Cloudflare quick tunnels complete a clean TLS handshake; if blocked by a campus firewall or ISP, it falls back seamlessly to a low-latency OpenSSH tunnel (`IPQoS=lowdelay`) with a `45s` public health watchdog.
   - On Windows boot, wake, or unlock, an alert pushes cleanly to your private `ntfy.sh` topic so your phone automatically refreshes its tunnel endpoint silently without notification spam.

---

## Features

- **Notifications & Quick Replies**: Real-time Android notifications synced to Windows cards and toasts, two-way dismiss, per-app mute filters, and inline replies.
- **SMS & Contacts**: Thread view, contact name resolution, new conversation composer, and multipart SMS dispatch.
- **Calls Signaling**: Live ringing/off-hook alerts, contact caller ID, and quick accept/decline/mute controls (voice routes natively over Bluetooth HFP).
- **Photos & Videos**: Phone album viewer on desktop Lightbox, one-click full-resolution clipboard copy, download, and remote delete.
- **File Transfers & Universal Clipboard**: Drag-and-drop Windows -> phone uploads, native Android Share menu target (`Send to PC`), phone storage browser, and two-way clipboard sync (including Android Quick Settings tile).
- **Phone Mirroring from Windows**: On-demand H.264-free JPEG phone screen mirroring paired with remote tap, swipe, scroll, keyboard typing, and hardware shortcuts.
- **My Laptop Control from Android**: High-definition Win32 GDI desktop viewer (inline and immersive landscape fullscreen with cutout-safe HUD and hidden system bars), touch cursor/drag control, keyboard input, `Lock PC` / `Sleep` / `Screen Off` / volume triggers, running app switcher & task killer, popup message alerts, and remote drive file browser.
- **UI & Customization**: Space Black and Brushed Titanium interface across Desktop and Android with Dark / Light / Auto themes and silent Windows startup integration (`HKCU\...\Run`).

---

## Engineering Highlights

- **Headless Windows Screen Capture**: Electron's built-in `desktopCapturer` fails intermittently when minimized to tray on Windows (`error 170`). Replaced it with a persistent warm PowerShell Win32 GDI process (`SetProcessDPIAware` + `HighQualityBicubic` downscaling) that captures cleanly even when backgrounded.
- **Zero-Queue Mobile Data Streaming**: Buffering live video frames over 4G/5G introduces multi-second lag spikes. Routing frames through a Kotlin `Channel(Channel.CONFLATED)` pipeline and decoding directly to `Bitmap.Config.RGB_565` drops stale frames automatically and cuts bitmap memory in half.
- **Immersive Fullscreen Stability**: Avoided Jetpack Compose `Dialog` window inset bugs on custom Android ROMs by hoisting the fullscreen viewer onto the root `Activity` window alongside `android:configChanges`, eliminating portrait snap-backs and keeping top/bottom system bars completely hidden.

---

## Installation (Prebuilt Releases)

Download the latest release from [GitHub Releases](https://github.com/R0hanG0yal/directconnect/releases):

1. **Windows 10/11 (x64)**:
   - Download and extract `DirectLink-Windows-x64.zip`.
   - Launch `DirectLink.exe`. Allow private network access if prompted by Windows Defender Firewall (`TCP 47890`).
2. **Android (Android 8.0+)**:
   - Download and install `app-release.apk`.
   - Open the **Pair** tab, scan the QR code shown in the desktop app, and grant permissions in the **Setup** tab (on Android 14+, if Accessibility or Notification Access is restricted after sideloading, tap *Open App Info -> 3-dot menu -> Allow restricted settings*).

---

## Downloads & Usage Notice

This repository hosts project documentation, issue tracking, and prebuilt releases only; application source code is not public. See [LICENSE](LICENSE) for full terms.

---

## Recent Updates (v1.0.x)

- **Redundant Background Tunnel Relay Sync**: Improved away-path reliability with redundant background relay orchestration for uninterrupted notifications, clipboard sync, and remote triggers off LAN.
- **Pinned TLS + Wake Watchdog Recovery**: Hardened pinned TLS connection handshakes alongside automated wake/network watchdog recovery when switching between Wi-Fi and mobile data or resuming from sleep.
- **Space Black + 3D Titanium Notification Branding**: Updated desktop and Android notification styling with the unified Space Black and 3D Titanium visual identity.

---

## Background Reliability Tips

- **Android Battery Optimization**: Set battery usage for **DirectLink** to **Unrestricted** in Android App Info so the foreground sync service and wake listeners stay active in the background.
- **Windows Tray App**: Keep `DirectLink.exe` running in the Windows system tray (with startup enabled if desired) so away-path tunnel sync and remote wakeups remain available off LAN.
