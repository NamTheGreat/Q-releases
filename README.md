# Q Audio

Stream Android system audio directly into your **macOS, Linux, or Windows** headphones alongside desktop audio — no virtual audio drivers required.

## Download Latest Installers

Grab the latest release from **[Releases](https://github.com/NamTheGreat/Q-releases/releases/latest)**:

| Platform | File | Requirements |
| :--- | :--- | :--- |
| **macOS** | `SoundApp-<version>-macOS-arm64.dmg` | macOS 13+ (Apple Silicon) |
| **Linux** | `Q-Audio-<version>-linux-x86_64.tar.gz` | Linux x86_64 (ALSA / PipeWire / PulseAudio) |
| **Windows** | `Q-Audio-<version>-windows-x86_64.zip` | Windows 10/11 x86_64 |
| **Android** | `Q-Audio-<version>-android.apk` | Android 10 (API 29) or newer |

---

## Install & Use

### 1. Desktop Receiver

#### macOS
1. Open the downloaded `.dmg` and drag **Sound App** into **Applications**.
2. Launch **Sound App** from Applications (first launch on ad-hoc builds: right-click **Sound App** → **Open**).
3. Click the **Q Audio** icon in your menu bar. Optional: toggle **Start at Login**.

#### Linux (`x86_64`)
1. Extract the archive and make the binary executable:
   ```bash
   tar -xzf Q-Audio-<version>-linux-x86_64.tar.gz
   chmod +x q-audio
   ```
2. Run in system tray mode (`--tray`) or terminal TUI:
   ```bash
   ./q-audio --tray
   # or for terminal UI with live meters:
   ./q-audio
   ```

#### Windows (`x86_64`)
1. Extract `Q-Audio-<version>-windows-x86_64.zip`.
2. Run in system tray mode (`--tray`) or terminal TUI:
   ```powershell
   .\q-audio.exe --tray
   # or for terminal UI with live meters:
   .\q-audio.exe
   ```

### 2. Android
1. Download `Q-Audio-<version>-android.apk` on your phone and tap to install (allow installing from your browser/Files app if prompted).
2. Open **Q Audio** and choose a connection mode:
   - **Wi-Fi:** Keep phone and computer on the same Wi-Fi — your desktop is discovered automatically (or tap **Connect Phone (IP & QR)** in the Mac menu bar / enter the IP shown in the tray or TUI).
   - **USB:** Plug your phone in over USB with USB Debugging enabled (requires `adb` on your computer).
   - **Tailscale:** Turn Tailscale VPN **ON** on both devices for streaming over cellular or remote networks.
3. Tap **Start Streaming** and approve the one-time Android audio capture prompt.

### Toggle Audio Anytime (No Re-Prompt)
Once started, you can pause and resume phone audio instantly without seeing the capture prompt again:
- **Phone:** Big Pause/Resume button, notification action, or the **Q Audio** Quick Settings tile.
- **macOS:** **Pause / Resume Phone Audio** in the menu bar popover.
- **Linux / Windows:** **Pause Phone Audio** in the system tray menu (or press `s` in the terminal TUI).

---

## Verify Downloads

Every release includes `SHA256SUMS.txt`:
- **macOS:** `shasum -a 256 -c SHA256SUMS.txt`
- **Linux:** `sha256sum -c SHA256SUMS.txt`
- **Windows (PowerShell):** `Get-FileHash <file> -Algorithm SHA256`

## Troubleshooting

- **macOS:** Click **Fix Connection** in the menu bar popover.
- **Linux / Windows:** Run `./q-audio --doctor` (or `.\q-audio.exe --doctor`) to check audio output, ports (`7878`/`7879`), firewall, Wi-Fi, Tailscale, `adb`, and IPC status.

## License

All rights reserved. Proprietary — prebuilt binaries are provided for personal use only; the source code is private and not open source.
