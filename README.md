<div align="center">

<img src="./assets/logo.png" alt="PopWave Pro Logo" width="110" />

# PopWave Pro

**Fully Customizable Bluetooth Connection Popup Studio & Zero-Battery Overlay Engine for Android**

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/AnabrataBiswas/PopWave-Pro/releases)
[![Version](https://img.shields.io/badge/Release-v1.0.0-00695C?style=for-the-badge&logo=github)](https://github.com/AnabrataBiswas/PopWave-Pro/releases/latest)
[![Engine](https://img.shields.io/badge/Standby-0%25%20Battery%20Drain-0288D1?style=for-the-badge&logo=lightning&logoColor=white)](#zero-battery-detection-engine)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Offline-455A64?style=for-the-badge&logo=shield&logoColor=white)](./SECURITY.md)
[![License](https://img.shields.io/badge/License-Freeware-5C6BC0?style=for-the-badge)](./LICENSE)

[Download APK](https://github.com/AnabrataBiswas/PopWave-Pro/releases/latest) • [Screenshots](#screenshots) • [Features](#a-to-z-customization-studio) • [Setup Guide](#installation--setup) • [Report a Bug](https://github.com/AnabrataBiswas/PopWave-Pro/issues/new/choose)

</div>

---

> [!IMPORTANT]
> ### Media & Video Content Disclaimer
> **PopWave Pro does NOT bundle, host, or provide any third-party product videos or 3D device animations shown in the preview screenshots.**
>
> All product animations, renders, GIFs, or videos displayed on popups must be supplied by the user — either created using **AI video/image generators**, designed personally, or sourced independently from **official brand sources**. Any third-party brand names, headphones, earbuds, or app icons visible in screenshots (such as Sony, realme, or media players) belong strictly to their respective owners and are shown solely to demonstrate the app's customization capabilities.

---

## Overview

**PopWave Pro** brings flagship-grade, iOS/HyperOS-style Bluetooth connection popups to Android — engineered from the ground up for **complete A-to-Z visual customization** and **zero background battery drain**.

Instead of locking you into static presets, PopWave Pro includes a full **1:1 Live Studio Editor** where every detail of your popup — from custom MP4/WebM animations and **Liquid Transparent** styling to TWS battery rings, card geometry, typography, audio effects, and **direct music app launch buttons** — can be tailored per Bluetooth device and exported as portable ZIP template bundles.

---

## Screenshots

<div align="center">

| Paired Devices & Global Popup | Templates Gallery & ZIP Bundles | Studio Editor — Media Sources |
| :---: | :---: | :---: |
| <img src="./screenshots/01-devices-home.jpg" width="250" alt="Devices Home Screen" /> | <img src="./screenshots/02-templates-gallery.jpg" width="250" alt="Templates Gallery" /> | <img src="./screenshots/03-studio-media.jpg" width="250" alt="Studio Media Tab" /> |

| Studio Editor — Battery Modes | Live System Overlay Popup | Settings & Zero-Battery Engine |
| :---: | :---: | :---: |
| <img src="./screenshots/04-studio-battery.jpg" width="250" alt="Studio Battery Tab" /> | <img src="./screenshots/05-live-overlay-popup.jpg" width="250" alt="Live Overlay Test" /> | <img src="./screenshots/06-settings-engine.jpg" width="250" alt="Settings and Engine" /> |

</div>

---

## A-to-Z Customization Studio

Design every single pixel of your popup with live 1:1 previews, Undo/Redo history, `TWS Sim` battery simulation, `Show Anim` playback, and instant `Test Live Overlay` rendering.

### 1. Flexible Media Engine (`Media`)
* **Built-in Animated:** Ready-to-use native animated visuals right out of the box.
* **Local Video (`MP4` / `WebM`):** Import your own AI-generated 3D loops, unboxing clips, or official product animations.
* **Animated GIF & Static Image:** Full support for crisp local GIFs, transparent PNGs, and WebP images.
* **Remote Image / GIF URL:** Load visuals directly from web links without storing large files locally.
* **Custom Framing & Shapes:** Tailor media framing, ovals, rounded frames, and proportions to match your card layout.

### 2. Card Layout, Shapes & Liquid Transparent Mode (`Card`)
* **Liquid Transparent & Glass Styling:** Create sleek translucent, liquid-glass, light, or dark popups that blend seamlessly over any wallpaper or app.
* **Position & Geometry:** Customize where the popup appears (Bottom Card, etc.), corner curvature, borders, spacing, and entry/exit motion such as **Spring Slide Up**.
* **Auto-Dismiss Progress Bar:** Clean visual countdown bar along the popup edge.

### 3. Complete Typography Control (`Text`)
* **Full Text Customization:** Edit device display names, connection status text (`Connected`, custom subtitles), font styles, colors, sizes, and visibility for every label.

### 4. Dynamic Battery Indicators (`Battery`)
* **Multiple Battery Themes:** Choose between **Classic Icon**, **Circular Ring**, and customizable indicator styles.
* **Smart Detection Modes:**
  * `Auto-Detect TWS / Single` — Automatically adapts to earbuds vs. single-battery headphones/speakers.
  * `TWS (Left / Right / Box)` — Independent toggles and percentage readouts for **Left Earbud (L)**, **Right Earbud (R)**, and **Charging Case (Box)**.
  * `Single Battery Only` — Clean unified battery indicator for headphones, neckbands, or speakers.
* **Auto-Hide Intelligence:** Automatically hides the battery indicator if a Bluetooth device reports `-1` (unsupported battery reporting).

### 5. Direct App Launch & Quick Media Buttons (`Buttons`)
* **Launch Any App Directly:** Bind customizable buttons right on the main popup to immediately open your favorite music player or utility app (e.g., Yuma, YouTube Music, Spotify, or any installed app).
* **Instant Media Control:** Trigger **Play Media** with a single tap the moment your headphones or earbuds connect.

### 6. Custom Audio & Popup Behavior (`Audio` & `Behavior`)
* **Custom Sound Feedback:** Assign custom audio cues for connection or disconnection events.
* **Per-Device Trigger Rules:** Configure each paired device individually for `Connect Only` or `Connect + Disconnect`, assign a dedicated custom profile, or fall back automatically to your **Default Global Popup**.

### 7. Templates Gallery & Portable ZIP Bundles
* **1:1 Visual Gallery:** Browse starter presets and your custom templates with accurate live previews.
* **Full ZIP Export & Import (With Media):** Share or back up complete templates — including layout settings and embedded media — in a single `.zip` bundle with one tap.

---

## Zero-Battery Detection Engine

PopWave Pro is built for maximum OEM reliability without sacrificing battery life:

| Engine Feature | How It Works |
| :--- | :--- |
| **Event-Driven Standby (BT On)** | Listens strictly to passive OS Bluetooth connection broadcasts — **zero polling** and **zero background device scans**. |
| **Zero-Battery Standby (Sleep when BT Off)** | Stays completely dormant with **0% battery usage** whenever Bluetooth is OFF, waking automatically only when Bluetooth turns ON. |
| **Persistent Silent Service Mode** | Optional minimal `connectedDevice` foreground listener engineered for aggressive OEM battery managers (**MIUI, HyperOS, ColorOS, and OneUI**). |
| **Show on Lock Screen** | Briefly wakes the display (`5s`) and renders the overlay cleanly above the lock screen keyguard when connecting while locked. |
| **Smart Debounce Window** | Configurable **`2s` / `4s` / `6s` / `8s`** debounce filter to ignore duplicate `ACL` + `A2DP` Bluetooth broadcast triggers. |
| **Permission Health Dashboard** | Built-in `4 of 4` permission checker to verify every required system permission at a glance. |

---

## Installation & Setup

1. **Download the APK:** Grab the latest `PopWave-Pro-v1.0.0.apk` from the [**Releases**](https://github.com/AnabrataBiswas/PopWave-Pro/releases/latest) section.
2. **Install on Android:** Open the downloaded `.apk` file and allow installation from unknown sources if prompted.
3. **Verify Permissions:** Open **Settings -> Permission Health Dashboard** inside PopWave Pro and grant all `4 of 4` required permissions (Bluetooth, Display Over Other Apps, Notifications, and Battery Optimization exemption).
4. **Configure OEM Persistence (Recommended):** If you use **HyperOS, MIUI, ColorOS, Realme UI, or OneUI**, enable **Persistent Silent Service Mode** in Settings and lock the app from aggressive battery killing for instant popup triggers.
5. **Customize Your Popup:** Open the **Studio** tab, pick your media (AI-generated video, official animation, GIF, or built-in preset), customize your battery style and quick-launch music buttons, hit **Save**, and assign the template to your Bluetooth device!

---

## Source Availability Notice

This repository serves as the **official distribution hub** for PopWave Pro — hosting verified APK releases, documentation, security transparency, community issue tracking, and template guidelines. Full application source code is not hosted in this repository.

---

## Support & Developer

Created by **Anabrata Biswas**.

If PopWave Pro upgraded your daily Bluetooth experience, consider starring the repository or supporting future updates:

<div align="center">

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/abheroism0s)
[![Instagram](https://img.shields.io/badge/Instagram-%40abheroism-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/abheroism)

</div>
