# Frequently asked questions

## What is GRAVITY OS?

GRAVITY OS is Nihaal Menon's customization of Android-x86 9.0-r2 for x86_64 PCs, with GRAVITY visual styling and the GRAVITY AI app preinstalled. See the [project overview](../README.md).

## Where do I download it?

Use the [official GRAVITY OS download page](https://gravityos-download.vercel.app/). It provides access to the final ISO.

## Is the ISO hosted on GitHub?

No. The ISO is about 1.23 GB and is hosted separately through the official download page. This GitHub repository currently contains documentation and release information, not the ISO binary or the complete operating-system source tree.

## What computer architecture is supported?

The published image is for **x86_64 (64-bit)** PCs. It is not a 32-bit build.

## Does it support BIOS and UEFI?

The final image is reported to include BIOS and UEFI boot entries. Whether it boots successfully still depends on the computer's firmware and hardware.

## What are the minimum RAM and storage requirements?

A verified minimum hardware specification has not been published. Available memory, graphics hardware, storage, and firmware can affect whether the system boots and runs. Test in a virtual machine before using a physical computer.

## Does installing it replace my current operating system?

The ISO is a bootable image, but the effect of any installation depends on the installer choices and target disk. Do not assume an install is non-destructive. Back up important files and do not proceed with disk or partition changes unless you understand them.

## How can I check that my download is valid?

Calculate the ISO's SHA-256 hash and compare the full value against the [checksum in the README](../README.md#verify-your-iso). A mismatch means you should not use that copy.

## Why is the setup wizard disabled?

The setup wizard is disabled in the configured default build. The project does not currently publish a separate first-run wizard configuration guide.

## Is every PC supported?

No universal hardware compatibility guarantee is available. Test on your own hardware or in a VM and report reproducible issues through the [issue tracker](https://github.com/liquidgravity3633-ui/GRAVITY-OS/issues).

## Is this the original Android-x86 project?

No. GRAVITY OS is a customization built on Android-x86 9.0-r2. Upstream Android-x86 and third-party software retain their own licenses and notices.

## Where can I report a problem?

Read [SUPPORT.md](../SUPPORT.md), then [open an issue](https://github.com/liquidgravity3633-ui/GRAVITY-OS/issues).
