<div align="center">

<img src="assets/geoport-ios-icon.png" alt="GeoPort for iOS" width="112" />

# GeoPort for iOS

**Untethered, on-device GPS location simulation for iPhone & iPad.**  
Built on the CoreDevice architecture behind [GeoPort Desktop](https://github.com/GeoPortApp/geoport-desktop) — without needing a computer beside you.

[![Platform](https://img.shields.io/badge/Platform-iOS%2017%20%E2%80%93%20iOS%2026%2B-0A84FF?style=flat-square&logo=apple&logoColor=white)](https://geoport.me/ios.html)
[![Status](https://img.shields.io/badge/Release-Invite%20Beta%20%2F%20Pre--Launch-30D158?style=flat-square)](https://geoport.me/ios.html)
[![Website](https://img.shields.io/badge/Web-geoport.me%2Fios-5E5CE6?style=flat-square)](https://geoport.me/ios.html)
[![Setup Guide](https://img.shields.io/badge/Docs-Setup%20Guide-64D2FF?style=flat-square)](https://geoport.me/guide.html)
[![Desktop Repo](https://img.shields.io/badge/Desktop-geoport--desktop-1F2937?style=flat-square&logo=github)](https://github.com/GeoPortApp/geoport-desktop)

</div>

---

## Overview

For years, simulating GPS coordinates on modern iOS (especially iOS 17 and newer) meant keeping your iPhone tethered to a Mac or PC over USB or local Wi-Fi so a desktop tunnel could drive Apple's `CoreDevice` developer services.

**GeoPort for iOS** brings that entire stack natively onto the device itself. Using a lightweight SwiftUI interface backed by a compiled Rust `CoreDevice` + `RPPairing` userspace engine, your iPhone establishes its own local loopback session (`10.7.0.1`) after a one-time developer pairing setup — letting you test location-aware apps, geofences, routes, and regional services anywhere over Wi-Fi or mobile data.

- **No jailbreak required** — communicates over Apple's standard Developer Mode location simulation channel.
- **No modified third-party apps** — location updates apply cleanly at the iOS system level and revert instantly with **Restore GPS**.
- **Native performance & battery care** — engineered in SwiftUI and Rust with zero background web-server overhead.

---

## App Preview

<div align="center">
<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/teleport-dark.png" alt="Dark Mode Teleport & Compass D-Pad" width="250" /><br />
      <sub><b>Instant Teleport & Compass D-Pad</b><br />Search any address or coordinates, nudge step-by-step, or restore real GPS in one tap.</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/street-routing.png" alt="Street-Snapped Route Simulation" width="250" /><br />
      <sub><b>Street-Snapped Movement & GPX</b><br />Simulate realistic Walk, Run, Cycle, or Drive speeds along real road geometry or imported GPX tracks.</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/fuel-overlay.png" alt="Live Fuel Price Discovery" width="250" /><br />
      <sub><b>Built-In Regional Fuel Overlay</b><br />Browse live Australian station prices by fuel grade and state with one-tap coordinate lock.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/teleport-light.png" alt="Contrast-Tuned Light Mode" width="250" /><br />
      <sub><b>Contrast-Tuned Light & Dark Themes</b><br />Readable outdoors or at night with Standard, Hybrid, and Satellite map layers.</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/pairing-setup.png" alt="Guided Loopback & Pairing Setup" width="250" /><br />
      <sub><b>Guided On-Device Setup</b><br />Clear step-by-step diagnostics for LocalDevVPN loopback and `.mobiledevicepairing` import.</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/settings-themes.png" alt="Settings, Icons & Startup Options" width="250" /><br />
      <sub><b>Thoughtful Everyday Controls</b><br />Choose startup behaviour (Actual GPS, Last Teleport, or Favourite) and custom Home Screen icons.</sub>
    </td>
  </tr>
</table>
</div>

---

## Key Capabilities

- **Truly Untethered Operation** — Pair once, then change or hold coordinates from anywhere without a laptop on the same network.
- **Address Search, Favourites & Coordinate Lock** — Jump to landmarks, street addresses, or exact `lat, lng` coordinates and save frequent test pins.
- **Floating Micro-Step D-Pad** — Fine-tune your position in configurable metre increments directly on the map.
- **Street-Snapped Routing & GPX Playback** — Generate turn-by-turn routes to any pin or load `.gpx` files with live pace controls, pause/resume, and loop mode.
- **Clean One-Tap Reset** — Tap **Restore GPS** at any time to release the simulation session and return immediately to hardware GPS.

---

## GeoPort Desktop vs. GeoPort for iOS

GeoPort is available as two distinct editions under the [GeoPortApp](https://github.com/GeoPortApp) organization:

| | [GeoPort Desktop](https://github.com/GeoPortApp/geoport-desktop) | **GeoPort for iOS** (This Repo) |
| :--- | :--- | :--- |
| **Runs On** | macOS, Windows & Linux | Directly on iPhone & iPad (iOS 17 – iOS 26+) |
| **Computer Needed During Use?** | Yes (USB or same-network Wi-Fi) | **No** — 100% untethered after initial pairing |
| **Pricing & Model** | Free & Open Source (MIT) | **Free Tier** included + optional Pro Pass |
| **Best For** | Desk-based QA, multi-device labs & open-source contributors | Everyday untethered mobility, field testing & travel |

---

## Free Tier & Optional Pro Pass

GeoPort for iOS is free to install and try with no account registration required:

- **Free Tier (Included):** Full pairing diagnostics, interactive map search, saved favourites, compass D-pad, and time-boxed teleportation sessions.
- **GeoPort Pro (Optional Upgrade):** Supports ongoing iOS protocol maintenance and unlocks **unlimited location hold duration**, **street-snapped route simulation**, **GPX track import**, and **custom speed controls**. Flexible 24-Hour, 30-Day, and 12-Month passes are available directly in-app (12-Month Pro covers up to 2 personal devices).

---

## Availability & Installation

GeoPort for iOS is currently in **final pre-launch beta** ahead of public SideStore and `.ipa` release distribution.

- **Join the Launch / Beta List:** [**geoport.me/ios.html**](https://geoport.me/ios.html)
- **Read the Pairing & Setup Walkthrough:** [**geoport.me/guide.html**](https://geoport.me/guide.html)

> [!NOTE]
> Public download links (including one-tap SideStore source integration and signed release `.ipa` assets) will be published here and on [geoport.me/ios.html](https://geoport.me/ios.html) at public launch.

---

## Open Source Foundations & Acknowledgements

GeoPort grows alongside the open-source iOS developer tooling community and builds upon several great open-source projects:

- [**GeoPort Desktop**](https://github.com/GeoPortApp/geoport-desktop) *(MIT)* — Our open-source location simulation suite for macOS, Windows, and Linux.
- [**`idevice`**](https://github.com/jkcoxson/idevice) by Jackson Coxson *(MIT)* — Rust implementation of Apple `CoreDevice`, `RPPairing`, DVT `LocationSimulation`, and userspace TCP (`jktcp`).
- [**LocalDevVPN**](https://apps.apple.com/app/localdevvpn/id6755608044) — App Store local loopback companion for SideStore and free Apple ID setups.
- Core Rust ecosystem libraries including `tokio`, `ring`, `plist`, and `serde`.

---

## Feedback, Bug Reports & Support

This repository is the official home for **GeoPort for iOS** release notes, setup documentation, and community issue tracking:

- **Bug Reports & Feature Requests:** Open an issue in [**Issues**](https://github.com/GeoPortApp/geoport-ios/issues)
- **Setup & Pairing Help:** Check the [**iOS Setup Guide**](https://geoport.me/guide.html)
- **Direct Support:** `support@geoport.me`

---

<div align="center">
<sub>© GeoPort · <a href="https://geoport.me">geoport.me</a> · Looking for the open-source desktop app? Visit <a href="https://github.com/GeoPortApp/geoport-desktop">GeoPortApp/geoport-desktop</a>.</sub>
</div>
