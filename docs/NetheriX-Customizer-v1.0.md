# NetheriX Customizer v1.0

NetheriX Customizer is a KDE Plasma appearance center for NetheriX_OS, based on Debian 13 Trixie amd64.

## Features

- Dashboard with current appearance and actions to apply or undo changes.
- Plasma desktop themes, color schemes and application styles.
- Four presets with concrete color, theme, wallpaper, panel and icon settings: NetheriX OLED Dark, NetheriX Matrix, NetheriX Classic and NetheriX Light.
- Wallpaper selection from NetheriX collections or a local PNG, JPEG or WebP file.
- Panel height and visibility settings, plus desktop icon sizes.
- Appearance profiles can be saved, loaded, renamed, deleted, exported and imported as JSON. Imports are validated and are never executed.
- NAS integration displays the selected NAS profile and available power profile, and opens NAS settings. Customizer does not change power management.
- User configuration is backed up before applying changes. Undo restores the latest backup. The default layout action applies the Breeze layout after backing up.
- The default Plasma Welcome popup is suppressed through the system configuration. NetheriX first-run tools remain available.

## Launch

Open NetheriX Customizer from the KDE application menu or run `netherix-customizer` as your regular user.

Choose a preset or edit individual settings, then apply the changes from the dashboard. Loading a profile selects its settings for application. After restoring configuration files, log out and back in if Plasma has not refreshed all settings.

## Module layout

| Path | Purpose |
| --- | --- |
| `usr/lib/netherix-customizer/` | Qt interface and configuration logic |
| `usr/local/bin/netherix-customizer` | Launcher |
| `usr/share/applications/netherix-customizer.desktop` | KDE menu entry |
| `usr/share/color-schemes/NetheriX*.colors` | NetheriX color schemes |
| `etc/xdg/plasma-welcomerc` | Default Plasma Welcome behavior |
| `~/.local/share/netherix-customizer/` | User profiles and backups, respecting XDG data paths |

## Compatibility and limitations

Available themes and tools depend on the installed Plasma components. Missing components are reported. Panel and desktop changes require a running Plasma session. Screen saver controls and transparency settings are not implemented. Full ISO boot and fresh-account behavior require separate verification.

## NetheriX Adaptive System

NAS offers Automatic, Gaming, Server, Office, Maximum Gaming and Maximum Power Saving profiles. Its first-run wizard provides hardware information and profile selection. Hardware detection runs on the target system and available power mechanisms depend on installed tools and hardware.
