# WLED driver and native devices

Applies to `FocusRGB` `develop` (`eecfd5d`), `FocusRGB-Driver-Strip-WLED` **v0.1.0** (protocol `1.5`, `FocusRgb.PluginSdk` `1.5.0`). This page documents the WLED strip driver (`driver-strip-wled`) and native device management in `FocusRGB`.

## Installation

1. **Online in Devices (recommended):** Open **Settings** and enable **Include beta/pre-release plugins** (required for `0.x` pre-releases), then open **Devices** to discover, install, update, or remove `driver-strip-wled` directly.
2. **Custom ZIP:** Alternatively, download `FocusRGB-Driver-Strip-WLED.zip` from [FocusRGB-Driver-Strip-WLED releases](https://github.com/FocusRGB/FocusRGB-Driver-Strip-WLED/releases) and install it via **Plugins → Custom ZIP**. Review the manifest (`id`: `driver-strip-wled`, `roles`: `driver`, `resources`: `network.lan`) before confirming.
3. Once installed, drivers are managed under **Devices** rather than listed in **Plugins**.

## WLED discovery

- **Automatic mDNS discovery:** Keep the PC and WLED controllers on the same LAN multicast network. The driver scans `_wled._tcp.local.` automatically and repeats discovery every 10 seconds.
- **Manual WLED addresses:** If multicast is blocked or devices sit on a reachable subnet without mDNS, open the driver's settings and enter comma-separated LAN IPv4 addresses or hostnames under **Manual WLED addresses** (for example `192.168.1.30, desk.local`). Save the settings and restart the driver.
- **Scan bounds:** Each scan checks up to 64 addresses, with manual entries checked first. Only private and link-local IPv4 destinations are queried.

## Network setup

- **HTTP port 80:** The PC must be able to reach each controller over HTTP on port `80` to read `/json/info`.
- **UDP realtime port (default 21324):** The PC must be able to send UDP packets to each controller's advertised realtime port (default `21324`), and WLED must accept realtime UDP input.
- **Frame protocol:** Frames are sent as WLED `DNRGB` packets of up to 489 LEDs. LAN discovery and realtime UDP are unauthenticated; use only on a trusted LAN.

## Device management and native output

- **Devices tab:** Lists installed driver plugins and discovered devices with their online/offline status, name, zones (`main` with LED count read from `/json/info` `leds.count`), and update/removal actions. Known offline devices retain their canonical hardware identity (normalized MAC address for WLED).
- **Lighting source:** Switch **Settings → Lighting source** to **FocusRGB Built-in** and save to stream native effects directly to placed driver devices.
- **Layout placement:** Place reported WLED devices and zones in the **Layout** editor.
- **Lighting frame rate:** Configure output cadence under **Settings → Lighting frame rate** (`15`, `30`, or `60` fps; default `30`).
- **Apply native setup:** Use **Apply native setup** to save the current built-in effect, layout, and assigned devices (`native-setup.json`) for native fallback.
- **Single-writer safety and conflicts:** `FocusRGB` enforces one writer per physical device. If two addresses claim the same MAC address, output for that MAC is disabled until a scan resolves the conflict.
- **Timeouts, isolation, and recovery:** Frame requests have a 500 ms timeout; a timed-out or offline driver is isolated without blocking other targets. Recovered drivers require explicit user approval before resuming output.
- **Realtime expiry and non-interference:** There is no background frame queue or keepalive. When `FocusRGB` stops sending frames, WLED returns to its own preset after about 2 seconds. Neither `FocusRGB` nor the WLED driver implicitly changes WLED presets or SignalRGB device settings.

Assisted-by: Antigravity
