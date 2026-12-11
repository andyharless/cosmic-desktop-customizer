# Changelog

All notable changes to this skill are recorded here. The format is loosely based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The repo has no version numbers yet, so entries are grouped by date.

## 2026-12-11 — Desktop icons

### Added
- **SKILL.md:** A "desktop icons" workflow: find the XDG Desktop folder, check `show_content`, write the launcher to `~/.local/share/applications` and copy it to the desktop, choose `StartupWMClass`, and get an icon (including writing out the PNG frame stored in a Windows `.ico`). Checked against the `cosmic-files` source: it launches `.desktop` files directly, with no executable bit or trust prompt needed. Written after making an Antigravity desktop icon on Pop!_OS 24.04 / COSMIC 1.12.
- **SKILL.md:** A note to point out desktop filenames that look like secrets, without repeating them.

### Changed
- **SKILL.md, README.md:** The list of places the skill writes to now includes `~/.local/share/icons` and the Desktop folder. The skill description mentions desktop icons and app launchers.

## 2026-12-11 — Initial version

- `SKILL.md`, `README.md`, `LICENSE` (MIT), and `.gitignore`, written in Claude Code (Opus) and modeled on gnome-desktop-customizer.
- Config formats were checked against the pop-os source (`cosmic-files` at the installed commit `ac84b8f`, and current `cosmic-settings-daemon`, `cosmic-comp`, `cosmic-panel`, `cosmic-applets`, `libcosmic`, `cosmic-bg`, `cosmic-term`, `cosmic-settings`) and against the files on a Pop!_OS 24.04 system running COSMIC 1.12. No settings were changed on that system while testing, so the write workflows have not been exercised end to end.
