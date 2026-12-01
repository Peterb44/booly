# BOOLY OS — permanent no-vibration requirement

The intended behavior is that the phone never vibrates in normal operation. This includes touch feedback, keyboard feedback, long-press feedback, notifications, calls, alarms, boot/shutdown effects, and applications requesting vibration.

## Implementation layers to audit

1. **Android framework and services:** ensure vibration requests are consistently suppressed, including legacy and modern vibrator APIs.
2. **Device configuration and overlays:** remove or disable vibration feedback defaults without breaking unrelated haptics or input behavior.
3. **Vibrator HAL / vendor services:** ensure no hardware vibrator service can activate the actuator.
4. **Kernel and device tree:** identify the actual Exynos 7870 vibrator driver, device-tree node, regulator/GPIO/PWM controls and dependencies. Disable only the verified vibrator path; do not guess driver names or remove shared power resources.
5. **Recovery and boot stages:** Android framework changes do not control independent recovery, bootloader or early-boot code. Test these separately.
6. **Validation:** verify no vibration for touch, keyboard, calls, alarms, notifications, app API requests, reboot, shutdown and recovery.

## Completion criteria

The requirement is complete only after source-level review and physical testing on the SM-G610F. If bootloader or recovery firmware independently drives the motor, a ROM-only change cannot guarantee silence in those stages; that limitation must be resolved separately or documented.

**Current state: NOT IMPLEMENTED.** This file records the requirement; it does not disable the hardware by itself.
