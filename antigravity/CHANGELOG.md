# Changelog

## [0.1.5] - 2026-12-29

### Changed
- Enable Antigravity CLI updates on add-on startup by default. Existing saved settings are preserved.

## [0.1.4] - 2026-12-29

### Fixed
- Move the default tmux configuration to `/etc/tmux.conf` so it is loaded even with `HOME=/homeassistant/.antigravity` while still allowing user overrides in `~/.tmux.conf`.

### Changed
- Update repository source URL metadata to `nanaka5437/robsonfelix-hass-addons`.

## [0.1.3] - 2026-12-29

### Changed
- Migrate the add-on base image from Alpine (musl) to Debian Trixie (glibc) so Antigravity CLI installation and `agy update` use the supported official Linux (glibc) release manifest.

## [0.1.2] - 2026-12-10

### Added
- Publish model quota remaining, used, and reset sensors through MQTT Discovery.
- Read usage through the official `agy usage --json` command without accessing or refreshing credentials separately.

## [0.1.1] - 2026-12-10

### Added
- Added a floating planet icon for the Home Assistant add-on store.

## [0.1.0] - 2026-12-10

### Added
- Initial Home Assistant add-on for Antigravity CLI with an ingress web terminal.
- Persistent CLI state and optional Home Assistant MCP integration.
- Verified musl CLI installation with optional update on startup.
