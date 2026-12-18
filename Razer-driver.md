# Razer driver (BlackWidow V4)

Applies to `FocusRGB` `develop` (`a94e9b8`), `FocusRGB-Driver-Razer` **v0.1.0** (protocol `1.6`, `FocusRgb.PluginSdk` `1.6.0`). This page documents the official Razer driver (`driver-razer`) on Windows x64/ARM64.

## Supported hardware

- **Wired Razer BlackWidow V4** (`VID_1532`, `PID_0287`), **ANSI** (default, 114 keys) and **ISO** (115 keys) layouts.
- Drives the `main` zone with 2D local coordinates on a 24 × 9 grid: all keys plus 18 side underglow LEDs (9 along each side) moving together.
- Other Razer product IDs are excluded until verified.

## Installation

1. Open **Settings** and enable **Include beta/pre-release plugins** (required for `0.x` pre-releases).
2. Open **Devices** to discover and install `driver-razer` online. USB HID access (`usb.hid`) is required; only the lighting interface (`MI_03`) is opened.
3. Once installed, drivers are managed under **Devices** rather than listed in **Plugins**.

## Setup & Synapse coexistence

- Keep **Razer Synapse** running if you use macros, extra keys, or media controls.
- In Razer Chroma, switch lighting for the BlackWidow V4 to **Dynamic Lighting**.
- In **Windows Settings**, turn **Dynamic Lighting off**, and stop any other RGB software controlling the keyboard so only one writer controls the device.

## Configuration & layout placement

- **Keyboard layout:** In **Devices → Configure**, set **Keyboard layout** to `ansi` (default) or `iso`, save, and restart the driver.
- **LED map (`ledMap`):** The driver generates a read-only informational `ledMap` from the active layout at startup. Edits to `ledMap` in Configure do not affect output; use **Reset** in Configure to refresh the displayed map (reselect `iso` before saving if needed).
- **Layout placement:** Place the `main` zone in **Layout** and use **Apply native setup** to save your built-in effect, layout, and assigned devices. Recheck placement after changing the keyboard layout.

## Release & recovery

- **Release & watchdog:** On `driver/release` or after about 2 seconds without frames, the driver restores hardware lighting mode.
- **Crash or USB stall recovery:** Because the keyboard has no guaranteed firmware timeout, a driver crash or blocked USB call can leave the last colors displayed. Stop the driver, unplug and reconnect the keyboard to reset it, then restart the driver and approve recovery in `FocusRGB` before resuming output.

Assisted-by: Antigravity
