# AtlasAC Mobile

On-device Android forensic inspection and anti-cheat signature analysis tool for Minecraft mobile environments.

Inspects local storage, launcher mod directories, `.jar`/`.zip` archives, and client artifacts directly on Android devices without sacrificing runtime responsiveness.

> This repository hosts official technical documentation and prebuilt Android APK releases. Source code is maintained privately.

---

## Important Notice

AtlasAC Mobile requests local storage access to inspect installed launcher directories, mods, and archive payloads.

- Play Protect or third-party mobile security scanners may display unknown-source warnings for sideloaded APKs.
- All scanning runs strictly on-device with no external data transmission.

---

## How It Works

### Phase 1 — Storage & Launcher Discovery
- Enumerates target Android storage paths, Minecraft mobile launcher directories, mod folders, and download locations.
- Filters candidate archives and client payloads while skipping unrelated media and system directories to preserve scan speed.

### Phase 2 — Archive & Signature Inspection
- Inspects `.jar`, `.zip`, and client metadata descriptors directly on-device.
- Evaluates multi-rule static signatures and heuristic patterns against known cheat clients, modified archives, and suspicious artifacts.

### Phase 3 — Classification & Reporting
- Categorizes findings by rule match, archive provenance, and file path.
- Generates structured local session reports accessible from the in-app Reports view.

---

## Interface

<table>
  <tr>
    <td align="center"><img src="assets/scan_result.png" width="260" alt="Scan Results"/><br/><sub>Inspection Results</sub></td>
    <td align="center"><img src="assets/reports.png" width="260" alt="Reports"/><br/><sub>Session Reports</sub></td>
    <td align="center"><img src="assets/settings.png" width="260" alt="Settings"/><br/><sub>Configuration</sub></td>
  </tr>
</table>

---

## System Requirements

- Android device (ARM64 / ARMv7).
- Local storage access permission for scanning launcher and download directories.
- Verified layout stability across portrait, landscape, and system font scaling up to `200%`.

---

## Security & Privacy

- **Offline On-Device Analysis:** No scan data or personal files leave the device.
- **Read-Only Scanning:** Mod files and launcher directories are never altered.
- **Lightweight Execution:** Engineered to maintain smooth UI responsiveness during full scans.

---

## Download

Prebuilt Android packages (`AtlasAC-Mobil-4.7+.apk`) are published under [GitHub Releases](https://github.com/EverVerity/AtlasAC-Mobile/releases).

---

## Maintainer

- **Author:** EverVerity
- **GitHub:** [EverVerity](https://github.com/EverVerity)
