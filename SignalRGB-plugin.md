# SignalRGB plugin

Applies to **FocusRGB-Plugin-SignalRGB v1.0.0** (contract 1.0, published .NET SDK 1.0.0) and FocusRGB `develop` at `fc569c3` (pre-Slice 21).

## Requirements and setup

Install and start SignalRGB yourself before using this plugin. It never starts SignalRGB implicitly. Keep your existing devices, placements and routing configured in SignalRGB.

Install the official **signalrgb** package from FocusRGB's **Plugins** tab and enable it. See [Installing plugins](Installing-plugins). Then choose an installed effect from the provider catalog in the Profiles editor and save the profile. Manual or automatic profile selection requests the saved effect through SignalRGB's documented application URL.

The effect catalog is a degraded, read-only view of installed bundled and downloaded effects. A catalog entry may be unavailable or restricted; the app reports that status rather than inventing provider support.

## What “unverified” means

A successful application-URL submission reports **unverified**, not a confirmed visible lighting change. The plugin cannot read back whether physical devices displayed the requested effect. Use the actual lights to verify visible output; the desired profile shown in FocusRGB is not proof of applied output.

**Custom, unverified** on a package is a different label: it indicates an unverified package origin, not the provider's effect-readback limitation.

## Layout and provider loss

Layout catalog, selection and export are **unsupported** in v1.0.0. Omitting a layout sends no layout command and preserves SignalRGB's current placements. Do not expect FocusRGB to create or overwrite layouts through this plugin.

If SignalRGB is not running, the plugin reports **provider-not-running**. FocusRGB remains responsive and shows pending/fallback output as applicable. Recovered plugins require explicit approval before resuming output.

## Package resources

The manifest declares `process.read` to detect the running provider, `filesystem.read` to find the launcher/effect files, and `process.start` to submit an application URL after the running-process check succeeds. It does not perform native WLED writes.

Source and releases: [FocusRGB-Plugin-SignalRGB](https://github.com/FocusRGB/FocusRGB-Plugin-SignalRGB).

Assisted-by: OpenAI Codex
