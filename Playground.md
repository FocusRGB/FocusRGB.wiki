# Playground output plugin

Applies to `FocusRGB` `develop` and `FocusRGB-Plugin-Playground` **v0.1.0** (protocol `1.7`, `FocusRgb.PluginSdk` `1.7.0`). This page documents the **Playground** web preview plugin (`playground`).

## What Playground does

Playground lets you inspect FocusRGB's live native lighting output in a local browser window without needing physical RGB hardware—or alongside your real devices.

- **Read-only live preview:** Displays all installed FocusRGB drivers and their reported devices, zones, LED positions, and live RGB frames using protocol `1.7` (`preview.devices`).
- **Freeform board:** Drag and resize device cards on the board; positions and sizes are saved locally in the plugin's data directory.
- **Status visibility:** Disabled or unavailable drivers show a status badge, and offline devices are dimmed.

## Installation and opening

1. **Online in Plugins (recommended):** Open **Settings** and enable **Include beta/pre-release plugins** (required for `0.x` pre-releases), then open **Plugins** to install and enable `playground`.
2. **Custom ZIP:** Alternatively, download `FocusRGB-Plugin-Playground.zip` from [FocusRGB-Plugin-Playground releases](https://github.com/FocusRGB/FocusRGB-Plugin-Playground/releases) and install it via **Plugins → Custom ZIP**.
3. **Open the preview:** Open **Configure** for `playground`:
   - Copy the **Preview URL** (`previewUrl`) into your browser (newer FocusRGB builds with protocol `1.8` support show an **Open** button when the plugin updates to it), or
   - Enable **Open preview on startup** (`autoOpenBrowser`, off by default) and restart the plugin.

## Limits and security

- **Color approximation:** Colors shown on a computer monitor are an approximation of physical LEDs. Brightness, diffusion, and indirect lighting (such as under-desk or behind-monitor strips) look different on real hardware.
- **Local loopback only:** The HTTP server binds strictly to `127.0.0.1` with a per-session token in the URL. All assets are bundled offline—no external network calls or remote access.
- **Read-only:** Playground never registers virtual hardware devices or writes to physical controllers.

Assisted-by: Antigravity
