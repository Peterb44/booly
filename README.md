# BOOLY OS 16 — Samsung Galaxy J7 Prime

**Target device:** Samsung Galaxy J7 Prime (SM-G610F), codename `on7xelte`, Exynos 7870.

This repository is the device bring-up and integration workspace for BOOLY OS 16, targeting the LineageOS 23.2 / Android 16 source branch.

> **Important status:** This repository is a prepared project scaffold, not a complete ROM source tree and not a flashable build. The Android platform source is fetched separately with Google's `repo` tool. The device-specific kernel, device tree, proprietary vendor files, partition layout, and Android 16 compatibility work must be completed and verified before a build can be considered usable.

## Repository layout

- `device/samsung/on7xelte/` — device configuration and product makefiles (bring-up pending).
- `kernel/samsung/exynos7870/` — device kernel source/integration (Android 16 compatibility pending).
- `vendor/samsung/on7xelte/` — proprietary device blobs (must be extracted from a legally obtained matching firmware/device).
- `local_manifests/booly.xml` — additional Repo projects; only add repositories/branches after verifying they exist and are compatible.
- `docs/` — device support and bring-up notes.
- `.github/workflows/validate-project.yml` — XML/project validation only; it does not sync Android source or build an image.

## Android platform source

The upstream LineageOS manifest currently publishes the `lineage-23.2` branch. Initialize a separate Linux build workspace with:

```sh
repo init -u https://github.com/LineageOS/android.git -b lineage-23.2 --git-lfs --no-clone-bundle
repo sync
```

Then copy this repository's `local_manifests/booly.xml` into `.repo/local_manifests/` before syncing device-specific projects. Do not add guessed project URLs or old branches: the J7 Prime source repositories currently known to this project are from older Android generations and are not proof of Android 16 compatibility.

## Build host

A full Android 16 build needs a large Linux workspace, substantial RAM, fast storage, and a supported toolchain. A standard GitHub-hosted runner does not provide a reliable environment for a complete LineageOS sync and device build. Use a suitably provisioned self-hosted Linux runner or dedicated build machine.

## No-vibration requirement

BOOLY OS must have vibration disabled as a device-level feature, not merely by hiding a Settings toggle. See [docs/NO_VIBRATION.md](docs/NO_VIBRATION.md). Do not claim this requirement is complete until the framework, device configuration, kernel/driver path, and independent boot/recovery behavior have been audited and tested.

## Current readiness

See [docs/DEVICE_STATUS.md](docs/DEVICE_STATUS.md). No flashable ZIP or image is produced by this repository at this stage.
