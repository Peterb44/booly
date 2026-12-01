# on7xelte source imports (reference only)

This directory contains source files copied into BOOLY OS for analysis and porting.

## Imported device configuration
Original repository: https://github.com/DevOtag-Open-Source/android_device_samsung_on7xelte
Source branch: `twelve` (Android 12-era tree)

Imported:
- `device/BoardConfig.mk`
- `device/device.mk`
- `device/AndroidProducts.mk`
- `device/lineage_on7xelte.mk`
- `device/lineage.dependencies`
- `device/proprietary-files.txt`

## Imported kernel configuration
Original repository: https://github.com/Exynos7870/android_kernel_samsung_exynos7870
Source branch: `lineage-16.0` (Android 9-era kernel tree)

Imported:
- `lineage_on7xelte_defconfig`

## Imported vendor makefile
Original repository: https://github.com/Exynos7870/proprietary_vendor_samsung_on7xelte
Source branch: `lineage-16.0` (Android 9-era vendor tree)

Imported:
- `on7xelte-vendor.mk`

## Important compatibility status
These are genuine on7xelte source files, but they are legacy references, not an Android 16 port. They are intentionally kept under `imports/` and are NOT wired into the Android 16 build manifest. Several settings, partition assumptions, HAL versions, paths, and build variables require migration and validation against LineageOS 23.2 / Android 16.

No proprietary binary blobs were copied. `proprietary-files.txt` is only an extraction manifest; the required blobs must be extracted from firmware legally obtained for the exact SM-G610F variant and then audited.

No ROM build was started.
