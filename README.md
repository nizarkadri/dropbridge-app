# DropBridge

**Smooth, private, two-way sharing between your phone (Android & iPhone) and laptop — with zero social logins, zero background battery drain, and zero QR rescanning.**

Tap **Share → DropBridge** inside Instagram, Photos, YouTube, Safari, Chrome, or Files on your phone and it lands straight in your laptop inbox & browser extension in under a second. Send browser tabs, links, screenshots, or files right back to your phone anytime.

---

## Download Installers (`v1.0.0`)

All ready-to-install files are hosted under **[Releases](https://github.com/nizarkadri/dropbridge-app/releases/latest)**:

| Platform | Download | How to Install |
| :--- | :--- | :--- |
| **Laptop Hub (Windows / macOS / Linux)** | [`DropBridge-Laptop-Hub.zip`](https://github.com/nizarkadri/dropbridge-app/releases/latest/download/DropBridge-Laptop-Hub.zip) | Unzip → double-click `start.bat` on Windows (or run `npm start`). Requires **Node.js 22.13+**. |
| **Android App** | [`DropBridge.apk`](https://github.com/nizarkadri/dropbridge-app/releases/latest/download/DropBridge.apk) | Copy to your Android phone and tap to install (or `adb install -r DropBridge.apk`). |
| **iPhone App (iOS)** | [`DropBridge.ipa`](https://github.com/nizarkadri/dropbridge-app/releases/latest/download/DropBridge.ipa) | Install via [Sideloadly](https://sideloadly.io), [AltStore](https://altstore.io), or Xcode (includes native iOS **Share Extension**). |
| **Chrome / Edge Extension** | [`DropBridge-Extension.zip`](https://github.com/nizarkadri/dropbridge-app/releases/latest/download/DropBridge-Extension.zip) | Unzip → open `chrome://extensions` or `edge://extensions` → **Developer mode** → **Load unpacked**. |

---

## Why DropBridge?

- **No social accounts logged in on both devices** — share Instagram posts, Reels, YouTube links, photos, notes, and files without keeping WhatsApp/Telegram/Instagram logged in on your laptop.
- **0% background battery drain on phone** — nothing stays connected in the background. The phone app only wakes when you tap **Share** or open your synced feed.
- **Pair ONCE forever (no QR scanning)** — discovers your laptop on Wi-Fi and pairs permanently with a single **Approve Forever** click on your laptop.
- **Native OS Share Sheet** — appears directly inside Instagram, Photos, Safari, Chrome, YouTube, and Files on both Android and iOS.
- **100% local & private** — everything stays on your laptop in a local SQLite database with a private device token.

---

## Quick Setup (2 Minutes)

### 1. Run the Laptop Hub
1. Install **Node.js 22.13+** from https://nodejs.org (if not already installed).
2. Download and unzip **`DropBridge-Laptop-Hub.zip`**.
3. Double-click **`start.bat`** on Windows (or run `npm start` in Terminal on macOS/Linux).
4. Your Laptop Inbox opens automatically at **`http://localhost:4747`**.
   - When Windows Firewall prompts for Node.js, click **Allow** so your phone on the same Wi-Fi can reach your laptop.

### 2. Add the Chrome / Edge Browser Extension
1. Download and unzip **`DropBridge-Extension.zip`**.
2. Open `chrome://extensions` (Chrome) or `edge://extensions` (Edge).
3. Turn ON **Developer mode** (top right) → click **Load unpacked** → select the unzipped `extension` folder.
4. Pin **DropBridge** to your toolbar for live unread badges, click-to-open desktop notifications, and 1-click **"Send Current Tab to Phone"**.

### 3. Install & Pair Your Phone (Once Forever)
- **Android:** Download **`DropBridge.apk`** on your phone and tap to install.
- **iPhone:** Download **`DropBridge.ipa`** on your computer and install via [Sideloadly](https://sideloadly.io) or [AltStore](https://altstore.io). On your iPhone, trust your Apple ID in **Settings → General → VPN & Device Management**, and turn ON **Settings → Privacy & Security → Local Network → DropBridge**.
- **Pair Once:** Open **DropBridge** on your phone (on the same Wi-Fi as your laptop) → tap **Connect Once** next to your laptop *(or enter the Wi-Fi IP shown in the laptop terminal)* → click **✓ Approve Forever** on `http://localhost:4747`.

### 4. Share Anything!
- **Phone → Laptop:** Tap **Share → DropBridge** in Instagram, Photos, YouTube, Safari, Chrome, or Files.
- **Laptop → Phone:** Click the Chrome/Edge extension button (**Send Current Tab to Phone**), right-click any link/image, or drag-and-drop files into `http://localhost:4747`.
