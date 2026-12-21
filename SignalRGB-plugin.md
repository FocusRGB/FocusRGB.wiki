# SignalRGB plugin

Applies to **FocusRGB-Plugin-SignalRGB** and FocusRGB `develop` (fresh installs default to **FocusRGB Built-in** lighting; SignalRGB is an optional external provider plugin).

## Migrating from SignalRGB to FocusRGB Built-in

If you previously used SignalRGB as your external provider and want FocusRGB to drive your devices independently:

1. **Install native drivers:** Install and enable the driver plugins for your hardware from the **Plugins** tab—see [WLED driver](WLED-driver), [Razer driver](Razer-driver), and [Playground](Playground).
2. **Assign and place devices:** Open the **Layout** tab and place your enabled driver devices on the canvas.
3. **Switch lighting source:** Open **Settings → General**, change **Lighting source** from **External provider** to **FocusRGB Built-in**, and save. Your existing SignalRGB profile bindings remain preserved, and FocusRGB restores each profile's last saved built-in effect and layout whenever you switch back to **FocusRGB Built-in**.
4. **Review profile effects:** Open **Profiles** and verify the built-in effect and layout for each profile (fresh-install defaults use **Aurora Gradient** for `Default` and `Programming`, **Screen Ambience** for `Movie`, and **Horizontal Rainbow** for `Music`; additional effects such as an audio-reactive visualizer are tracked in [FocusRGB#270](https://github.com/FocusRGB/FocusRGB/issues/270)).
5. **Save native fallback (optional):** On the **Devices** tab, click **Apply native setup** to store your active profile's built-in effect, layout, and assigned devices for fallback.
6. **Verify with SignalRGB stopped:** Exit SignalRGB completely and confirm your required profiles, native drivers, and other plugins (such as Steam) work independently. Uninstalling SignalRGB or changing its system startup is a separate manual action.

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

Assisted-by: Antigravity
