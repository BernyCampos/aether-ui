# Aether UI v0.4.1 — Pelican rc.5 compatibility

**Pelican Panel:** `1.0.0-rc.5` (exact target) · **Plugin ID:** `aether-ui` · **API:** 1 · **License:** MIT.

## Changes

- Update `plugin.json` and package/test/release metadata for Pelican v1.0.0-rc.5, released 6 December 2026.
- Upstream rc.4 and rc.5 have identical `HasTheme`, `HasPluginSettings`, `ThemeService` and `EnvironmentWriterTrait` source.
- Preserve scoped native-theme CSS, Aether Atmosphere visuals, terminal/file controls and all existing settings without migrations or core modification.

## Distribution

`aether-ui-0.4.1.zip` is installable; `aether-ui-0.4.1-source.zip` is for development. CI checks PHP syntax, Node tests and ZIP integrity. GitHub Releases publication and the Pelican Hub update feed are separate.

## Limitations

Existing screenshots show Aether Atmosphere on **rc.4**, not rc.5. Full live rc.5 verification is still required for login/2FA, signed-in devices, scheduling, delayed file loading, Monaco dark mode, mobile console gestures, server permissions, theme switching, settings, upgrades and uninstall. Keep Aether v0.4.0 for rc.4 and do not bypass exact compatibility checks.
