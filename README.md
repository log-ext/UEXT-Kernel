# UEXT Kernel

Custom GKI kernel only for GKI android12.5.10 device, built with GitHub Actions.

> **Warning:** flashing a custom kernel can cause a bootloop. Use at your own risk.
> Always back up your `boot` partition before flashing.

## Variants
| Variant | Status | Description |
|---|---|---|
| Vanilla | Available | Unmodified Android Common Kernel, no root, no extra features |
| KernelSU-Next | Planned | Vanilla plus KernelSU-Next |
| Tweaked | Ideas only | Possible extra tweaks, nothing decided yet |

Each release states which variant it is and what differs from Vanilla.

## Current release: Vanilla
- Kernel: Android Common Kernel branch `android12-5.10-lts`, Linux 5.10.276
- Version string: `5.10.276-UEXT-Vanilla`
- No root, no feature changes. Source changes are limited to:
- Replaces the kernel only. The ramdisk is left untouched

## Installation
1. Flash the zip from recovery: Install, select the zip, swipe to flash.
2. Reboot to system.

## Restoring stock
- Restore your `boot` backup from recovery, or
- Flash the stock `boot.img` with fastboot:
```
fastboot flash boot boot.img
```

## EOL notice
Linux 5.10.276 is the final 5.10 release, and the 5.10 series is end of life. This kernel will not receive further upstream security patches.

## Source and build
- Source: https://android.googlesource.com/kernel/common, branch `android12-5.10-lts`, commit `d5c0b800f887a6b039cdd63a165cfc1806b872fa` (branch position on 3 December 2026)
- Manifest: `common-android12-5.10-lts`
- Build command: `LTO=thin BUILD_CONFIG=common/build.config.gki.aarch64 build/build.sh`
- The full automated build is in `.github/workflows/build.yml`
- Zip packaging config: `anykernel/anykernel.sh` (based on [AnyKernel3](https://github.com/osm0sis/AnyKernel3))

## License
The Linux kernel is licensed under GPL-2.0. AnyKernel3 is licensed as stated in its own repository.
