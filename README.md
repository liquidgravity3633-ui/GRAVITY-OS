# ☄️ GRAVITY OS

**Your system. Your universe.**

GRAVITY OS is a personal operating-system project by **Nihaal Menon**, built by customizing the Android-x86 9.0-r2 base for a distinctive GRAVITY experience on x86_64 PCs.

- **Official download page:** https://gravityos-download.vercel.app/
- **Project website:** https://gravityos.edgeone.dev/
- **Creator:** Nihaal Menon

## Download

Visit the [official GRAVITY OS download page](https://gravityos-download.vercel.app/) or use the [direct ISO download](https://www.dropbox.com/scl/fi/hqlja3cc2eku24x19y9sk/GravityOS-9.0-r2-x86_64-FINAL.iso?rlkey=yauyuezd7rh8sayoy574z8s1h&st=yp1uo0up&dl=1).

The ISO is hosted separately because the disk image is about 1.23 GB and is too large for a standard GitHub file upload.

| Release detail | Value |
|---|---|
| Release | GRAVITY OS 9.0-r2 x86_64 — FINAL |
| Build date | 5 December 2026 |
| Architecture | x86_64 |
| ISO size | 1,232,142,336 bytes (about 1.23 GB) |
| Base | Android-x86 9.0-r2 |
| Boot support | BIOS and UEFI boot entries |

## Highlights

- Custom GRAVITY visual identity with a blue cosmic / lattice-inspired look.
- Custom boot animation, wallpaper and icons.
- GRAVITY AI included as a preinstalled app.
- Mulch 131 WebView component (Chromium 131.0.6778.81) for improved support for modern web content.
- Setup wizard disabled in the configured default build.

## Verify the download

After downloading the ISO, calculate its SHA-256 checksum and compare it with this value:

```text
9f132e349a3e174e649aa037ce1417139010f21ce0e08dd12ca1eeb846439f7f
```

On Windows PowerShell:

```powershell
Get-FileHash .\GravityOS-9.0-r2-x86_64-FINAL.iso -Algorithm SHA256
```

This is the checksum recorded for the final ISO build.

## Quick start

1. Open the [official download page](https://gravityos-download.vercel.app/).
2. Download the x86_64 ISO.
3. Verify its SHA-256 checksum.
4. Use a suitable bootable-USB tool or a virtual machine to test the image.
5. Back up important data before installing any operating system. Hardware compatibility can vary.

## Project status

The 9.0-r2 final ISO has been built. The creator reports that final QA included four consecutive clean QEMU runs. This is a creator-reported test result, not an independent certification or a guarantee of compatibility with every PC. See the official download page for current download and release information.

## Credits and licensing

GRAVITY OS is a customization built on the Android-x86 9.0-r2 project and includes third-party components. Their original licenses and notices continue to apply. This repository currently provides project and release documentation; it does not contain the complete Android-x86 source tree or the ISO binary. This project does not claim ownership of the upstream Android-x86 project or third-party software. Review the relevant upstream and component licenses before redistributing modified components.

**Made by Nihaal Menon.**
