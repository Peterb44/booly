# Upstream source audit for BOOLY OS

Audit date: 2026-12-01

## Target

Samsung Galaxy J7 Prime, SM-G610F, codename `on7xelte`, Exynos 7870.

## Confirmed upstream references

| Component | Repository | Observed branch/status | Decision |
|---|---|---|---|
| Android platform | https://github.com/LineageOS/android | `lineage-23.2` | Platform manifest target only; does not supply device support |
| Device tree | https://github.com/Exynos7870/android_device_samsung_on7xelte | `lineage-16.0` | Legacy Android 9-era base; not safe to declare Android 16-ready |
| Kernel | https://github.com/Exynos7870/android_kernel_samsung_exynos7870 | `lineage-15.1` | Legacy kernel; requires substantial compatibility work |
| Proprietary vendor | https://github.com/Exynos7870/proprietary_vendor_samsung_on7xelte | `lineage-16.0` | Legacy blobs; must be audited/re-extracted for target firmware and Android version |
| Community device ecosystem | https://github.com/Exynos7870-Revived-Beta | `lineage-19.1` (Android 12L) | Useful technical reference, not an Android 16 source set for this target |
| Recent Exynos7870 releases | https://github.com/Exynos7870-labs/lineage_release | Recent LineageOS 22.2 releases found for other Exynos7870 models (including j5y17lte and a3y17lte); no verified on7xelte Android 16 release located | Do not transplant another model's device tree or vendor files |

## Important distinction

A common SoC does not make device trees, proprietary blobs, partition maps, or kernels interchangeable. A J5/A3/J7-family tree is not automatically suitable for the SM-G610F. Likewise, a LineageOS 22.2 release is Android 15-era, not Android 16.

## Missing deliverables before this repository can build BOOLY OS 16

- A verified `on7xelte` device tree ported to the LineageOS 23.2 build system.
- A kernel source and configuration that build and boot with the selected Android 16 userspace.
- Matching vendor blobs extracted from a known-good SM-G610F firmware/device dump, with licensing and provenance reviewed.
- Verified partition map, boot/recovery image format, fstab, init, SELinux policy, firmware dependencies, and recovery support.
- Framework/HAL/kernel implementation and physical test evidence for the no-vibration requirement.
- Successful clean build and on-device validation on the exact SM-G610F variant.

## No-vibration release gate

The no-vibration requirement is not implemented by adding a note or disabling a Settings preference. It must be traced through framework APIs, system services, vibrator HAL/service, device configuration, kernel driver, and any independent recovery/boot-stage controls. Only disable the confirmed actuator path; do not guess GPIOs, regulators, driver names, or shared resources.

## Build policy

This repository must not claim to contain a complete source tree or produce a flashable ROM until all missing deliverables above exist and are tested. The full Android platform is synced separately with `repo`; it should not be copied into this small GitHub repository. No build workflow is triggered by this audit.
