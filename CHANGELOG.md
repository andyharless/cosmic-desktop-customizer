# Changelog

All notable changes to this skill are recorded here. The format is loosely based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The repo has no version numbers yet, so entries are grouped by date.

## 2026-12-16 — Auto-mount drives

### Added
- **SKILL.md:** A workflow for mounting drives automatically when they're attached (at boot or when plugged in later, with or without a login), with no errors or boot delay when they're absent. It uses `/etc/fstab` lines with `noauto,nofail`, plus a udev rule that tells systemd to mount the drive when it appears. It explains why that combination beats plain `nofail` or `x-systemd.automount`, and covers filesystem options for NTFS, exFAT and ext4, switching a mounted drive over without a reboot, verifying, and undoing. Written after setting this up for two USB NTFS Chia plot drives on Pop!_OS 24.04 / COSMIC 1.12 (systemd 255).
- **SKILL.md:** Notes that `systemctl status` exits non-zero while a unit is still activating, which ends a `set -e` script early, and that `udevadm verify` checks a rules file.

### Changed
- **SKILL.md, README.md:** The safety rules now describe the one exception to "no system files": the auto-mount workflow edits `/etc/fstab` and `/etc/udev/rules.d/`, only after a backup, the user's explicit yes, and with the user typing their own sudo password. The skill description mentions auto-mounting drives.

## 2026-12-11 — Desktop icons

### Added
- **SKILL.md:** A "desktop icons" workflow: find the XDG Desktop folder, check `show_content`, write the launcher to `~/.local/share/applications` and copy it to the desktop, choose `StartupWMClass`, and get an icon (including writing out the PNG frame stored in a Windows `.ico`). Checked against the `cosmic-files` source: it launches `.desktop` files directly, with no executable bit or trust prompt needed. Written after making an Antigravity desktop icon on Pop!_OS 24.04 / COSMIC 1.12.
- **SKILL.md:** A note to point out desktop filenames that look like secrets, without repeating them.

### Changed
- **SKILL.md, README.md:** The list of places the skill writes to now includes `~/.local/share/icons` and the Desktop folder. The skill description mentions desktop icons and app launchers.

## 2026-12-11 — Initial version

- `SKILL.md`, `README.md`, `LICENSE` (MIT), and `.gitignore`, written in Claude Code (Opus) and modeled on gnome-desktop-customizer.
- Config formats were checked against the pop-os source (`cosmic-files` at the installed commit `ac84b8f`, and current `cosmic-settings-daemon`, `cosmic-comp`, `cosmic-panel`, `cosmic-applets`, `libcosmic`, `cosmic-bg`, `cosmic-term`, `cosmic-settings`) and against the files on a Pop!_OS 24.04 system running COSMIC 1.12. No settings were changed on that system while testing, so the write workflows have not been exercised end to end.
