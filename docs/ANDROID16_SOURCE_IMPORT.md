# Android 16 source import findings

Audit date: 2026-12-01
Target: Samsung Galaxy J7 Prime SM-G610F (on7xelte), Exynos 7870

## Search result

A GitHub repository named `ankursingh25643-crypto/Android16-on7xelte` was found by repository search. Its repository size is only 7 KB and its only readable source file is a short README titled `Android16-on7xelte`. Expected Android device build files (such as `device.mk`, `BoardConfig.mk`, product makefiles and manifest) were not present. It is not a usable Android 16 device tree and must not be imported as one.

The established device, kernel and vendor repositories remain:
- `Exynos7870/android_device_samsung_on7xelte` — branches `lineage-15.1` and `lineage-16.0`; legacy Android 8.1/9-era source.
- `Exynos7870/android_kernel_samsung_exynos7870` — branches `lineage-15.1` and `lineage-16.0`; legacy Android kernel integration.
- `Exynos7870/proprietary_vendor_samsung_on7xelte` — `lineage-16.0`; legacy proprietary blobs.
- `Exynos7870-Revived-Beta` — documented on7xelte support on `lineage-19.1` (Android 12L), not Android 16.

## Additional kernel research

A 2025 upstream Linux kernel patch series includes an initial mainline device-tree description for the Galaxy J7 Prime / on7xelte and Exynos 7870. This is useful hardware documentation, but it is Linux mainline work, not an Android 16 kernel, Android device tree, vendor tree, or flashable ROM. It cannot be substituted directly for the Android device stack.

## Import decision

No source files were copied into the Android 16 device, kernel, or vendor directories from these candidates. Doing so without a compatibility port would create a misleading, non-buildable tree and could produce an unsafe image.

The local manifest remains intentionally without project entries until an Android-16-compatible, mutually consistent set of device/kernel/vendor sources is identified. No build was started.

## Next required source

A complete Android 16 port requires:
1. Device tree ported to LineageOS 23.2 build rules.
2. A kernel with a compatible Android 16 userspace interface and verified boot configuration.
3. Matching SM-G610F proprietary blobs and firmware.
4. Verified partition and recovery configuration.
5. Physical boot and hardware validation, including the no-vibration requirement.
