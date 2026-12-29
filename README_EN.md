# Lutgo Mobile · iOS & Android Public Beta

[简体中文](README.md) | **English**

**Direct Camera Tethering & Hardware-Grade 16-bit Linear RAW Mobile Studio** — 100% local & offline, zero uploads, no account required, no ads, and zero Google Play Services (GMS) tracking dependencies.

- 🌐 **Download Landing Page**: https://hearts-ace.github.io/lutgo-mobile/?lang=en
- 🍎 **iOS TestFlight Public Beta (`0.1.0 (2)`)**: https://testflight.apple.com/join/dzdsN6Gp
- ▶️ **Android Google Play Closed Testing**: [1. Join Testers Group](https://groups.google.com/g/lutgo-mobile-testers) → [2. Opt-in as Tester](https://play.google.com/apps/testing/com.lutgo.lutgo) → [3. Install on Google Play](https://play.google.com/store/apps/details?id=com.lutgo.lutgo)
- 📦 **Android Direct APK (GitHub Releases)**: [Latest Release & Checksums](https://github.com/Hearts-Ace/lutgo-mobile/releases/latest)
- 🚀 **Android Fast Mirror (China / Lanzou)**: https://wwayb.lanzouw.com/s/lutgo (Password: `1111`)
- 📖 **Support & Connection Guide**: [support.html](https://hearts-ace.github.io/lutgo-mobile/support.html?lang=en)
- 🔒 **Privacy Policy**: [privacy.html](https://hearts-ace.github.io/lutgo-mobile/privacy.html?lang=en)

---

## 🍎 iOS / iPadOS Installation (TestFlight)

> Requirements: iPhone / iPad · iOS 17.0 or later

1. Install Apple's official **[TestFlight](https://apps.apple.com/app/testflight/id899247664)** app from the App Store.
2. Open the public invite link in Safari: **[https://testflight.apple.com/join/dzdsN6Gp](https://testflight.apple.com/join/dzdsN6Gp)**.
3. Tap **Accept / Install** to try the latest Lutgo Mobile iOS beta (`0.1.0 (2)`).

---

## 🤖 Android Installation

> Requirements: Android 8.0+ (`minSdk 26` / `targetSdk 36`, 16 KB page aligned, works on phones, foldables, and tablets — no Google Play Services required for APK install)

### Option 1: Google Play Closed Testing (Recommended for Global Users)

1. **Step 1 — Join the Google Group**: Open **[https://groups.google.com/g/lutgo-mobile-testers](https://groups.google.com/g/lutgo-mobile-testers)** and click **Join group**.
2. **Step 2 — Become a Tester**: Open **[https://play.google.com/apps/testing/com.lutgo.lutgo](https://play.google.com/apps/testing/com.lutgo.lutgo)** and click **Become a tester**.
3. **Step 3 — Install via Google Play**: Open **[https://play.google.com/store/apps/details?id=com.lutgo.lutgo](https://play.google.com/store/apps/details?id=com.lutgo.lutgo)** to install and receive automatic updates.

> **Tips**: Make sure your browser and the Google Play Store app are signed into the **same Gmail account**. If you previously installed a sideloaded APK, uninstall it first before switching to the Google Play build (your exported photos in `Pictures/Lutgo` & `Movies/Lutgo` will remain untouched). Keeping the app installed for 14 days helps Lutgo Mobile pass Google Play's production review!

### Option 2: Direct APK Download (No Google Play Required)

1. **Global (GitHub Releases)**: Visit the **[Latest GitHub Release](https://github.com/Hearts-Ace/lutgo-mobile/releases/latest)** to download the latest signed release APK and verify its SHA-256 checksum & signing certificate fingerprint.
2. **China Mirror (Lanzou)**: Open **[https://wwayb.lanzouw.com/s/lutgo](https://wwayb.lanzouw.com/s/lutgo)** in your system browser and enter password **`1111`**.
3. Tap the downloaded APK to install and allow **Install unknown apps** when prompted by Android.

---

## ✨ Core Features

- **Dual-Brand Camera Tethering (Sony & Fujifilm)**:
  - **Sony Alpha**: USB-C OTG Card Browser & PC Remote, QR one-tap Wi-Fi hotspot join, Bluetooth quick wake/connect, native **SSH Access Authentication** (A7M5 / A7R V / A7 IV 4.0+ etc.), and Wireless FTP live inbox.
  - **Fujifilm**: Bluetooth wake & pairing, Wi-Fi / USB-C camera browsing & live tether, and native `.RAF` RAW decoding (GFX & X-Trans bodies).
  - Optional foreground-only **Live Tether GPS Geotagging** (OFF by default; toggle in Settings, stored locally in EXIF with zero uploads).
- **16-bit Linear RAW Engine & 1:1 In-Camera Looks**:
  - Multi-illuminant color calibration & cross-body color alignment supporting `.ARW`, `.RAF`, `.DNG`, and native **10-bit 4:2:2 `.HIF`** decoding.
  - Automatically reads and restores in-camera **Sony Creative Looks** (with **0%–100% Filter Strength** blending smoothly toward native `ST`), custom `.bin` LUTs, and **Fujifilm Film Simulations**.
- **Optical Glow, Silver-Halide Grain & Precision Develop Studio**:
  - Physical **Optical Glow** (Black Mist, 41° TIR Halation, Anamorphic Streak & Off-Axis Ghosts, Multi-Axis Fraunhofer RGB Starburst) and **Silver-Halide CMY Film Grain**.
  - Interactive **4-channel PCHIP Tone Curve** (`Luma / R / G / B`), 8-band HSL editor, **Interactive Crop Overlay** (8 aspect presets, 90° rotate, flip, ±15° straighten, and Export `Apply Crop & Rotation` toggle), and dedicated **Photo Library** tab (star ratings, edited/exported filters, batch sync/export/reset).
- **Studio-Grade Export & 4-Language UI**:
  - True **4:4:4 high-quality JPEG** encoder, universal **HEIF** (hardware + offline software fallback across Android 8.0+), and **PNG** export with full EXIF preservation, perceptual `20%–100%` quality slider, live file-size estimation, and progress indicator.
  - Zero-restart 4-language interface: **简体中文 / 繁體中文 / English / 日本語**.
- **100% Local & Private**: No servers, no accounts, no analytics, no ads, and no cloud uploads — every RAW decode, grade, and export happens strictly on your device.

---

## 💬 Feedback & Community

- **Bug Reports & Feature Requests (English / Global)**: Open an issue in **[GitHub Issues](https://github.com/Hearts-Ace/lutgo-mobile/issues)** or email `zhaoyp997@gmail.com` with your phone model, OS version, camera model/firmware, and steps to reproduce.
- **WeChat Beta Group (Chinese Community / 微信测试群)**: Scan the QR code below to join the Chinese testing group (valid for 7 days; refreshed here when renewed).

<p align="center">
  <img src="assets/wechat-group-qr.jpg" alt="LutGo WeChat Beta Group QR Code" width="320" />
</p>
