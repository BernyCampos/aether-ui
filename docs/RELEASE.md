# Aether UI v0.4.2 — Pelican 1.x compatibility

**Panel constraint:** `^1.0.0` · **Plugin API:** 1.

- Allow stable Pelican 1.x versions, excluding 2.0.0.
- Preserve theme isolation, native theme selector, appearance and settings; no core changes or new migrations.
- Upstream rc.5 to 1.0.0 comparison leaves HasTheme, HasPluginSettings, ThemeService and EnvironmentWriterTrait unchanged.
- Verify PHP, Node and archive checks before publication. Live 1.0.0 and future minor release verification remains pending.

Install `aether-ui-0.4.2.zip`, not the source archive. Pelican Hub's hosted update feed must be updated separately. Use v0.4.1 for rc.5.

## Previous release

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
