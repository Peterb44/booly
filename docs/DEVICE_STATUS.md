# Device bring-up status — on7xelte

## Target

- Commercial device: Samsung Galaxy J7 Prime
- Model: SM-G610F
- Device codename: on7xelte
- SoC: Samsung Exynos 7870
- Target platform: Android 16 / LineageOS 23.2
- ROM name: BOOLY OS 16

## Verified project facts

- The upstream LineageOS Android manifest provides the `lineage-23.2` branch.
- The known public on7xelte device, kernel and vendor repositories identified so far are based on older Android branches.
- Their existence does not establish that they compile or boot on Android 16.
- This repository currently contains project scaffolding only; no complete device tree, kernel source, proprietary blobs, or flashable image has been imported.

## Required work before a first build

1. Obtain and audit a complete on7xelte device tree.
2. Port product configuration, BoardConfig, init, fstab, SELinux policy, overlays and hardware interfaces to Android 16.
3. Select and port a compatible Exynos 7870 kernel; resolve compiler, ABI, binder, filesystem, SELinux and vendor interface requirements.
4. Obtain matching proprietary vendor blobs and generate/verify extraction lists.
5. Confirm boot/recovery partition layout, boot image format, encryption, dynamic/static partitions and required repartitioning.
6. Add only verified project revisions to `local_manifests/booly.xml`.
7. Build, boot-test and validate core hardware before publishing any image.

## Release gate

Do not label a build as working or stable until it boots on the exact SM-G610F hardware and the core device functions have been tested. Do not flash experimental images to a daily-use device.
