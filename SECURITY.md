# Security & Privacy Policy

## Supported Versions

Only the latest official release distributed via this GitHub repository receives active bug fixes and security updates.

| Version | Supported |
| :--- | :--- |
| `1.0.x` | :white_check_mark: Supported |
| `< 1.0.0` | :x: Not Supported |

---

## Privacy & Zero-Telemetry Commitment

PopWave Pro operates **100% locally on your device**:
* **No Account Required:** No sign-ups, logins, or cloud profiles.
* **Zero Analytics or Tracking:** No telemetry SDKs, ad trackers, or background data uploads.
* **Local Media & Templates:** All custom videos, GIFs, images, audio clips, and ZIP template bundles remain strictly on your device storage (except when you explicitly enter a Remote Image/GIF URL in Studio).

---

## Permission Transparency

PopWave Pro includes an in-app **Permission Health Dashboard** (`4 of 4 permissions`) so you can verify why each permission is needed:

| Permission | Purpose |
| :--- | :--- |
| **Bluetooth / Nearby Devices** | Passively detects paired Bluetooth device connection/disconnection events and reads standard battery level metadata (`ACL` / `A2DP` / `HFP`). Never performs unsolicited background scans. |
| **Display Over Other Apps (System Overlay)** | Renders your custom Bluetooth popup cleanly above the home screen, active apps, or lock screen. |
| **Notifications** | Required by Android when **Persistent Silent Service Mode** is enabled to keep the minimal `connectedDevice` listener alive on strict OEM ROMs. |
| **Ignore Battery Optimizations (Optional)** | Prevents OEM battery savers (HyperOS, MIUI, ColorOS, OneUI) from killing the passive event listener while Bluetooth is ON. |

---

## Reporting a Security Issue

Always verify you downloaded the APK exclusively from the official [GitHub Releases](https://github.com/AnabrataBiswas/PopWave-Pro/releases) page.

If you discover a security vulnerability, privacy concern, or permission issue:
1. **Do not** disclose sensitive exploit details in a public comment if it puts users at risk.
2. Open a confidential report via GitHub **Security Advisories** (if enabled) or open an issue describing the concern without exposing private data.
3. Include your Android version, device model, app version, and clear steps to reproduce.

We review reports promptly and aim to acknowledge valid security submissions within **72 hours**.
