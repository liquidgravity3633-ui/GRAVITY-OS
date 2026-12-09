# Setup and testing guide

This guide covers how to obtain and cautiously test the GRAVITY OS 9.0-r2 x86_64 ISO. It is not a promise of compatibility with every computer.

## 1. Download the ISO

Use the [official GRAVITY OS download page](https://gravityos-download.vercel.app/). The page links to the hosted ISO:

- **File:** `GravityOS-9.0-r2-x86_64-FINAL.iso`
- **Size:** 1,232,142,336 bytes (about 1.23 GB)
- **Architecture:** x86_64
- **Base:** Android-x86 9.0-r2

Do not use a download that has been renamed or modified by an unknown third party.

## 2. Verify the download

On Windows, open PowerShell in the folder containing the ISO and run:

```powershell
Get-FileHash .\GravityOS-9.0-r2-x86_64-FINAL.iso -Algorithm SHA256
```

Compare the full result to this published checksum:

```text
9f132e349a3e174e649aa037ce1417139010f21ce0e08dd12ca1eeb846439f7f
```

Do not proceed with a file whose checksum does not match. Download it again from the official page and verify once more.

## 3. Test in a virtual machine first

Testing in a virtual machine is a good way to explore the ISO without changing the partitions on your everyday computer.

1. Create a new virtual machine in the virtualization software you already use.
2. Choose a 64-bit x86 guest profile where available.
3. Attach the GRAVITY OS ISO as the virtual optical disk.
4. Start the virtual machine and use its boot menu to boot from the ISO.
5. Check whether the system reaches its desktop and whether the included GRAVITY AI app opens.

Virtual-machine settings and hardware support vary by host software. There is no universal VM configuration guaranteed to work with every machine.

## 4. Testing from a USB drive

Only do this when you are comfortable identifying the correct removable drive.

1. Use a blank USB drive with enough capacity for the ISO.
2. Use a reputable ISO-writing utility to write the downloaded image.
3. Carefully confirm that the selected target is the USB drive—not an internal disk.
4. Be aware that writing an ISO normally erases the selected USB drive.
5. Eject the USB safely after the writing tool reports completion.
6. Use your computer's boot-device menu to select the USB device.

The build includes BIOS and UEFI boot entries. Which entry appears and whether the system boots depends on the computer's firmware and hardware.

## 5. Before installing to a computer

**Treat this build as a test release.**

- Back up important files before changing partitions or installing any operating system.
- Test the ISO in a virtual machine or from removable media first.
- Do not assume that every Wi-Fi adapter, GPU, audio device, or peripheral is supported.
- Do not proceed with an internal-disk installation unless you understand the installer and the effect it may have on existing data.
- The setup wizard is disabled in the configured default build; plan accordingly.

This repository does not currently publish a hardware compatibility list or a verified step-by-step internal-disk installation procedure. Do not guess at partitioning choices.

## 6. If something does not work

Read [SUPPORT.md](../SUPPORT.md) and open an [issue](https://github.com/liquidgravity3633-ui/GRAVITY-OS/issues). Include:

- The exact GRAVITY OS ISO version and whether its checksum matched.
- Physical PC or virtual machine, plus the VM software if applicable.
- CPU and graphics hardware, if known.
- Whether you selected BIOS or UEFI boot.
- The exact error text and the steps that reproduce it.

Do not post passwords, account credentials, private keys, serial numbers, or other sensitive information.

---

**Project:** [GRAVITY OS](https://gravityos.edgeone.dev/)  
**Downloads:** [Official download page](https://gravityos-download.vercel.app/)  
**Creator:** Nihaal Menon
