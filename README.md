# DropBridge

**Local-first, zero-battery-drain sharing between your phone (Android & iPhone) and laptop — with zero social logins, zero cloud accounts required, and a crisp Optical Monolith Lite interface.**

Tap **Share → DropBridge** inside Instagram, Photos, YouTube, Safari, Chrome, or Files on your phone and it lands straight in your laptop tray hub, dashboard, and browser extension in under a second. Send browser tabs, links, screenshots, or files right back to your phone anytime.

---

## Download Installers (`v2.1.0`)

All ready-to-install binaries are hosted under **[Releases](https://github.com/nizarkadri/dropbridge-app/releases/latest)**:

| Platform | Download | How to Install |
| :--- | :--- | :--- |
| **Windows Desktop App** | [`DropBridge-Setup-2.1.0.exe`](https://github.com/nizarkadri/dropbridge-app/releases/download/v2.1.0/DropBridge-Setup-2.1.0.exe) | Run the installer (bundles the local Hub, tray icon, and floating Drop Orb — no Node.js required). On SmartScreen, click **More info → Run anyway**. |
| **macOS (Apple Silicon)** | [`DropBridge-2.1.0-arm64.dmg`](https://github.com/nizarkadri/dropbridge-app/releases/download/v2.1.0/DropBridge-2.1.0-arm64.dmg) | Run `xattr -cr ~/Downloads/DropBridge-2.1.0-arm64.dmg`, open `.dmg`, and drag **DropBridge** to **Applications** (see macOS Apple Silicon note below if Gatekeeper says *"damaged"*). |
| **macOS (Intel)** | [`DropBridge-2.1.0-x64.dmg`](https://github.com/nizarkadri/dropbridge-app/releases/download/v2.1.0/DropBridge-2.1.0-x64.dmg) | Open `.dmg` and drag **DropBridge** to **Applications**. Same unsigned Gatekeeper note below. |
| **Android App** | [`DropBridge-2.1.0.apk`](https://github.com/nizarkadri/dropbridge-app/releases/download/v2.1.0/DropBridge-2.1.0.apk) | Copy to your Android phone and tap to install (or `adb install -r DropBridge-2.1.0.apk`). |
| **iPhone App (iOS)** | [`DropBridge-2.1.0.ipa`](https://github.com/nizarkadri/dropbridge-app/releases/download/v2.1.0/DropBridge-2.1.0.ipa) | Unsigned `.ipa` with App-Group-free native iOS **Share Extension**. Sideload via [Sideloadly](https://sideloadly.io), [AltStore](https://altstore.io), or [SideStore](https://sidestore.io) (works with a free Apple ID). |
| **Chrome / Edge Extension** | [`DropBridge-Extension-2.1.0.zip`](https://github.com/nizarkadri/dropbridge-app/releases/download/v2.1.0/DropBridge-Extension-2.1.0.zip) | Unzip → open `chrome://extensions` or `edge://extensions` → enable **Developer mode** → **Load unpacked**. |

> **Unsigned App Notes:** DropBridge desktop builds are currently unsigned indie releases.
> - **Windows SmartScreen:** Click **More info → Run anyway**.
> - **macOS (Apple Silicon M1–M4) — *"is damaged and can't be opened"*:** macOS attaches a download quarantine flag (`com.apple.quarantine`) and misleadingly reports unsigned ARM64 apps/DMGs as *"damaged"*. Clear quarantine in **Terminal**:
>   ```bash
>   # 1. Clear quarantine on the downloaded .dmg, then open it & drag DropBridge to Applications:
>   xattr -cr ~/Downloads/DropBridge-2.1.0-arm64.dmg
>
>   # 2. If launching DropBridge from Applications still warns, clear & ad-hoc sign the app:
>   xattr -cr /Applications/DropBridge.app && codesign --force --deep --sign - /Applications/DropBridge.app
>   ```
> - **macOS (Intel):** Go to **System Settings → Privacy & Security → Open Anyway**, or run `xattr -cr /Applications/DropBridge.app` in Terminal.

---

## What's New in `v2.1.0`

- **Optical Monolith Lite UI + Theme Toggle:** High-contrast **Obsidian Matte Black** and **White** themes unified across the laptop dashboard, mobile app, desktop floating Drop Orb, and Chrome/Edge extension.
- **Safe-by-Default Guest Admission & Role Promotion:** New incoming pairings start as temporary **Guests** (24h expiry) and can be promoted or demoted anytime (**Guest ↔ Friend ↔ Trusted Member**) with strict per-role isolation.
- **Discoverability Iris:** Toggle Hub LAN discoverability (`UDP` + `mDNS`) on or off at runtime directly from the dashboard.
- **Per-Drop Share Grants:** Grant individual Library drops to specific connected devices without exposing the rest of your private feed.
- **2+ Hub Share Sheet Destination Selector & Live Online LEDs:** When connected to multiple Hubs on mobile, pick the destination Hub right from the Share Sheet and see live Hub online status LEDs.
- **Zero-Dependency Native Desktop App:** Standalone Windows installer and macOS (`arm64` & `x64`) `.dmg` bundles featuring a system tray controller, draggable floating Drop Orb with full-screen suppression, and instant Quick Drop.

---

## Why DropBridge?

- **No social accounts logged in on both devices** — share Instagram posts, Reels, YouTube links, photos, notes, and files without keeping WhatsApp/Telegram/Instagram logged in on your laptop.
- **0% background battery drain on phone** — nothing stays connected in the background. The phone app only wakes when you tap **Share** or open your synced feed.
- **100% local & private** — everything stays on your laptop in a local SQLite database with per-device authentication tokens.
- **Native OS Share Sheet** — appears directly inside Instagram, Photos, Safari, Chrome, YouTube, and Files on both Android and iOS.

---

## Quick Setup (2 Minutes)

### 1. Install the Laptop Desktop App
1. Install **`DropBridge-Setup-2.1.0.exe`** (Windows) or **`DropBridge-2.1.0-{arm64,x64}.dmg`** (macOS).
2. Launch **DropBridge** — the local Hub starts automatically on port `4747` with a system tray icon and draggable floating Drop Orb.
   - If Windows Firewall prompts for **DropBridge**, allow access on your Wi-Fi network so your phone can reach your laptop.

### 2. Add the Chrome / Edge Browser Extension (Optional)
1. Download and unzip **`DropBridge-Extension-2.1.0.zip`**.
2. Open `chrome://extensions` (Chrome) or `edge://extensions` (Edge).
3. Turn ON **Developer mode** → click **Load unpacked** → select the unzipped folder.
4. Pin **DropBridge** to your toolbar for live unread badges, click-to-open notifications, and 1-click **"Send Current Tab"**.

### 3. Install & Pair Your Phone
- **Android:** Install **`DropBridge-2.1.0.apk`** directly on your phone.
- **iPhone:** Sideload **`DropBridge-2.1.0.ipa`** using [Sideloadly](https://sideloadly.io), [AltStore](https://altstore.io), or [SideStore](https://sidestore.io). Trust your developer profile in **Settings → General → VPN & Device Management**, and allow **Settings → Privacy & Security → Local Network → DropBridge**.
- **Pair on Wi-Fi:** Open **DropBridge** on your phone on the same Wi-Fi as your laptop → tap your discovered Hub → approve the connection on your laptop dashboard (promotable to **Trusted Member** or **Friend** anytime).

### 4. Share Anything
- **Phone → Laptop:** Tap **Share → DropBridge** in Instagram, Photos, YouTube, Safari, Chrome, or Files.
- **Laptop → Phone:** Drop files/links onto the floating **Drop Orb**, use the Chrome/Edge extension, or drag-and-drop into `http://localhost:4747`.
