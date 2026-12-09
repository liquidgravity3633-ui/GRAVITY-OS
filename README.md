<!--
  GRAVITY OS — project documentation
  Creator: Nihaal Menon
-->

<p align="center">
  <strong>☄️ GRAVITY OS</strong><br>
  <em>Your system. Your universe.</em>
</p>

<p align="center">
  A custom Android-x86 experience for 64-bit PCs.
</p>

<p align="center">
  <a href="https://gravityos-download.vercel.app/"><img alt="Download" src="https://img.shields.io/badge/DOWNLOAD-GRAVITY_OS-2563eb?style=for-the-badge"></a>
  <img alt="Architecture x86_64" src="https://img.shields.io/badge/ARCH-x86__64-0f172a?style=for-the-badge">
  <img alt="Base Android-x86 9.0-r2" src="https://img.shields.io/badge/BASE-Android--x86_9.0--r2-0f172a?style=for-the-badge">
  <img alt="Release 9.0-r2 Final" src="https://img.shields.io/badge/RELEASE-9.0--r2_FINAL-2563eb?style=for-the-badge">
</p>

<p align="center">
  <a href="https://gravityos-download.vercel.app/">Official Download</a> ·
  <a href="https://gravityos.edgeone.dev/">Project Website</a> ·
  <a href="RELEASE_NOTES.md">Release Notes</a> ·
  <a href="docs/INSTALLATION.md">Setup Guide</a> ·
  <a href="https://github.com/liquidgravity3633-ui/GRAVITY-OS/issues">Report an Issue</a>
</p>

---

## 🌌 About the project

**GRAVITY OS** is an independent operating-system customization project by **Nihaal Menon**. It is built on the **Android-x86 9.0-r2** base and gives the desktop-oriented x86_64 build a distinct GRAVITY identity.

The project combines a blue cosmic and lattice-inspired visual design, a custom boot experience, and the **GRAVITY AI** app preinstalled in the system.

> This repository is the project's documentation and release-information hub. It does not currently contain the complete operating-system source tree or the ISO binary.

## ⬇️ Get GRAVITY OS

<p align="center">
  <a href="https://gravityos-download.vercel.app/"><strong>☄️ OPEN THE OFFICIAL DOWNLOAD PAGE →</strong></a>
</p>

- **Official download page:** [gravityos-download.vercel.app](https://gravityos-download.vercel.app/)
- **Direct ISO download:** [Download GRAVITY OS 9.0-r2 FINAL](https://www.dropbox.com/scl/fi/hqlja3cc2eku24x19y9sk/GravityOS-9.0-r2-x86_64-FINAL.iso?rlkey=yauyuezd7rh8sayoy574z8s1h&st=yp1uo0up&dl=1)

The ISO is hosted separately because it is approximately 1.23 GB. The GitHub repository currently hosts documentation, not the ISO file.

## 📦 Release at a glance

| Detail | Information |
|---|---|
| Release | GRAVITY OS 9.0-r2 — FINAL |
| Build date | 5 December 2026 |
| Architecture | x86_64 (64-bit) |
| Base system | Android-x86 9.0-r2 |
| Image format | Bootable ISO |
| ISO size | 1,232,142,336 bytes (about 1.23 GB) |
| Boot entries | BIOS and UEFI |
| WebView component | Mulch 131 — Chromium 131.0.6778.81 |
| Creator | Nihaal Menon |

## ✨ What's included

- **GRAVITY visual identity** — custom blue cosmic and lattice-inspired styling.
- **Custom boot experience** — GRAVITY OS boot animation.
- **System visuals** — custom wallpaper and icons.
- **GRAVITY AI** — included as a preinstalled app.
- **Mulch WebView 131** — the build reports Chromium 131.0.6778.81 as its WebView component.
- **Configured first-run experience** — the setup wizard is disabled in the configured default build.

## 🧭 Start here

New to GRAVITY OS? Read the [Setup and testing guide](docs/INSTALLATION.md) before booting the ISO. You can also check the [FAQ](docs/FAQ.md).

1. Open the [official download page](https://gravityos-download.vercel.app/).
2. Download the x86_64 ISO.
3. Verify the SHA-256 checksum below.
4. Test in a virtual machine or from a bootable USB before considering installation.
5. Back up important files before making changes to a computer's storage.

## 🔐 Verify your ISO

Verifying the checksum helps confirm that your downloaded file matches the recorded final build.

**SHA-256**

```text
9f132e349a3e174e649aa037ce1417139010f21ce0e08dd12ca1eeb846439f7f
```

**Windows PowerShell**

```powershell
Get-FileHash .\GravityOS-9.0-r2-x86_64-FINAL.iso -Algorithm SHA256
```

Compare the complete SHA-256 value printed by PowerShell with the value above. The checksum is the value recorded for the final ISO build.

## 🧪 Testing status

The creator reports that final quality checks included **four consecutive clean QEMU runs**. This is a creator-reported test result, not an independent certification. It does not guarantee that the image will work on every PC, graphics adapter, or virtual-machine configuration.

Hardware compatibility can vary. Please test first, keep backups, and report reproducible issues with your device or VM details.

## 🗂️ Repository map

```text
GRAVITY-OS/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── config.yml
│   │   └── feature_request.md
│   └── pull_request_template.md
├── docs/
│   ├── FAQ.md
│   └── INSTALLATION.md
├── CONTRIBUTING.md
├── README.md
├── RELEASE_NOTES.md
└── SUPPORT.md
```

## 🐛 Found a problem?

Please read [SUPPORT.md](SUPPORT.md) and then [open an issue](https://github.com/liquidgravity3633-ui/GRAVITY-OS/issues). Include the ISO version, whether you used a physical PC or virtual machine, your CPU/GPU where relevant, and the exact steps needed to reproduce the issue. Do not include passwords, private keys, or other personal information. For documentation contributions, see [CONTRIBUTING.md](CONTRIBUTING.md).

## ⚖️ Credits and licensing

GRAVITY OS is based on **Android-x86 9.0-r2** and includes third-party software components. The original licenses, copyright notices, and redistribution conditions for upstream projects and bundled components continue to apply.

This repository does not claim ownership of Android-x86 or third-party software. It currently provides GRAVITY OS project documentation and release information; it is not the complete source tree. Check the applicable upstream and component licenses before redistributing any modified system or bundled software.

---

<p align="center">
  <strong>Made by Nihaal Menon</strong><br>
  <em>☄️ GRAVITY OS — Your system. Your universe.</em>
</p>
