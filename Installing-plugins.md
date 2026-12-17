# Installing plugins

Applies to FocusRGB `develop` at `f87ffb3`. Desktop packaging and an installer are not released yet; follow the [repository build instructions](https://github.com/FocusRGB/FocusRGB#build-and-test).

## Official plugins

1. Open **Plugins**. Official discovery contacts GitHub when this page opens or when you select **Refresh**; it does not continually poll for releases.
2. Choose **Download** for a compatible official plugin.
3. Review the verified package identity and declared resources in the confirmation. Choose whether to enable the plugin after installation, then confirm. Download, verification and installation complete in one action.
4. Check the **Installed** entry for its version and running state. Use **Enable** or **Disable** to control it. A compatible newer official release offers **Update to v…**.

Official discovery searches repositories in the FocusRGB organization with the `focusrgb-plugin` topic. A release supplies a ZIP, a standalone `focusrgb-plugin.json`, and `SHA256SUMS`. Installation verifies the manifest and archive; it does not grant operating-system sandboxing to plugin processes. Review the declared resources before confirming.

Verified downloaded packages are cached for reuse. If GitHub is unavailable, a cached catalog/package may remain usable; new downloads require network access. An unavailable plugin does not imply that lighting was applied.

## Custom plugins

Use the custom-install controls on **Plugins** to choose a ZIP, a GitHub repository URL, or an existing package folder. Review the manifest and resource declaration before confirming. These packages are labelled **Custom, unverified**; this label concerns package origin and is separate from a provider reporting unverified output.

Only install custom code you trust. A plugin runs as a separate process with your Windows account's access; the manifest's resources describe its expected use, not a security sandbox.

Device drivers (such as `driver-strip-wled`) install through the custom ZIP path for now and appear under **Devices** rather than **Plugins**. See [WLED driver and native devices](WLED-driver).

## Configuration and removal

**Configure** is available when the package provides the supported settings schema. Changes are saved under `%LOCALAPPDATA%\FocusRGB\plugin-data\<id>\settings.json`, separately from the installed package. **Reset** restores field defaults in the editor; **Cancel** does not save. If saved data is malformed or oversized, Configure opens defaults with a recovery notice and archives the original before an explicit save.

**Uninstall** stops that plugin process before removing its package. FocusRGB keeps running and reports affected output or catalogs unavailable. If a plugin crashes and recovers, output requires explicit approval before it resumes.

See [SignalRGB plugin](SignalRGB-plugin) for that provider's requirements and limitations.

Assisted-by: Antigravity
