# AtlasAC-Mobile

On-device Android anti-cheat and forensic signature analyzer for Minecraft mobile screenshare verification.

AtlasAC-Mobile inspects installed packages, local mod archives, launcher directories, and device integrity indicators directly on Android with fast offline HTML/text report generation.

> This repository hosts official documentation, the open-source Rust release integrity verifier, and prebuilt APK releases. Proprietary detection signatures and heuristics are maintained privately.

---

## Architecture Overview

### On-Device Archive & Package Inspection
- Scans Minecraft client directories, mod archives, and installed applications for known cheat signatures, tampered archives, and suspicious behavioral indicators.
- Includes a built-in trusted allowlist to minimize false positives on legitimate community mods while maintaining deep content inspection on modified files.

### Launcher & Device Integrity Verification
- Checks device privilege state, launcher traces, and local artifacts without modifying user files.

### Offline Forensic Reporting
- Generates self-contained HTML and plain-text audit reports locally for rapid review and sharing.

---

## Interface

<p align="center">
  <img src="assets/scan_result.png" alt="Scan Overview" width="250" />
  &nbsp;&nbsp;
  <img src="assets/reports.png" alt="Audit Reports" width="250" />
  &nbsp;&nbsp;
  <img src="assets/settings.png" alt="Allowlist & Settings" width="250" />
</p>

---

## System Requirements

- Android 9.0+ (arm64-v8a / armeabi-v7a)
- Storage access permission required for local mod and archive inspection

---

## Download & SHA-256 Verification

Official APK releases are published under [GitHub Releases](https://github.com/EverVerity/AtlasAC-Mobile/releases).

| Platform | Package | SHA-256 |
|---|---|---|
| Android | `AtlasAC-Mobil-4.7+.apk` | `0e1c12fe4deb036404537297fd9cd25ebf12b60dc4489cfda0d6be3be5ca08f4` |

---

## VirusTotal Verification

Official APK release scan summary:

| Package | Detection Ratio | Report |
|---|---:|---|
| `AtlasAC-Mobil-4.7+.apk` | **0 / 67** | [View VirusTotal Report](https://www.virustotal.com/gui/file/0e1c12fe4deb036404537297fd9cd25ebf12b60dc4489cfda0d6be3be5ca08f4) |

- **Clean Across All 67 Engines:** Zero malicious or suspicious detections. All package and mod inspection runs offline on-device without transmitting user data.

---

## License & Notice

Proprietary software. Unauthorized reverse engineering, decompilation, or development of bypass mechanisms against this tool is prohibited.

## Maintainer

- **Author:** EverVerity
- **GitHub:** [EverVerity](https://github.com/EverVerity)
