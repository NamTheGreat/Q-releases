# Q Audio

Stream Android system audio directly into your Mac headphones alongside Mac audio — no virtual audio drivers required.

## Download Latest Installers

Grab the latest release from **[Releases](https://github.com/NamTheGreat/Q-releases/releases/latest)**:

| Platform | File | Requirements |
| :--- | :--- | :--- |
| **macOS** | `SoundApp-<version>-macOS-arm64.dmg` | macOS 13+ (Apple Silicon) |
| **Android** | `Q-Audio-<version>-android.apk` | Android 10 (API 29) or newer |

---

## Install & Use

### 1. macOS
1. Open the downloaded `.dmg` and drag **Sound App** into **Applications**.
2. Launch **Sound App** from Applications (first launch on ad-hoc builds: right-click **Sound App** → **Open**).
3. Click the **Q Audio** icon in your menu bar. Optional: toggle **Start at Login**.

### 2. Android
1. Download `Q-Audio-<version>-android.apk` on your phone and tap to install (allow installing from your browser/Files app if prompted).
2. Open **Q Audio** and choose a connection mode:
   - **Wi-Fi:** Keep phone and Mac on the same Wi-Fi — your Mac is discovered automatically (or tap **Connect Phone (IP & QR)** in the Mac menu bar).
   - **USB:** Plug your phone in over USB with USB Debugging enabled (requires `adb` on Mac).
   - **Tailscale:** Turn Tailscale VPN **ON** on both devices for streaming over cellular or remote networks.
3. Tap **Start Streaming** and approve the one-time Android audio capture prompt.

### Toggle Audio Anytime (No Re-Prompt)
Once started, you can pause and resume phone audio instantly without seeing the capture prompt again:
- **Phone:** Big Pause/Resume button, notification action, or the **Q Audio** Quick Settings tile.
- **Mac:** **Pause / Resume Phone Audio** in the menu bar popover.

---

## Verify Downloads

Every release includes `SHA256SUMS.txt`. Verify on macOS with:
```bash
shasum -a 256 -c SHA256SUMS.txt
```

## Troubleshooting

Click **Fix Connection** in the Mac menu bar popover to run built-in connection diagnostics for audio output, ports (`7878`/`7879`), firewall, Wi-Fi, Tailscale, and USB.