# cosmic-desktop-customizer

> **Note:** This skill was written with the help of Claude (Anthropic's AI assistant) and has not been fully reviewed or tested by a human. Its config formats were checked against the COSMIC source code (pop-os repositories, December 2026) and against a live Pop!_OS 24.04 / COSMIC 1.12 system, but COSMIC is changing quickly. Review what Claude proposes before letting it make changes, and please open an issue if you find a mistake.

An [Agent Skill](https://www.anthropic.com/news/skills) for [Claude Code](https://claude.com/claude-code) (and any other harness that supports the same `SKILL.md` format) that teaches Claude how to customize the [COSMIC](https://system76.com/cosmic) desktop on Pop!_OS — safely, and without you having to dig through COSMIC's source to find the right config file.

It's the COSMIC counterpart to [gnome-desktop-customizer](https://github.com/andyharless/gnome-desktop-customizer). The big difference: COSMIC doesn't use `gsettings`/`dconf`. Each setting is a small [RON](https://github.com/ron-rs/ron) file under `~/.config/cosmic/<component>/v1/`, overriding a default in `/usr/share/cosmic`, and most changes apply live.

## What it's for

Ask Claude things like:

- "Add an 'Open in VS Code' option to the right-click menu in Files"
- "Add a right-click action that makes the selected files executable"
- "Set up Super+Alt+M to open the audio mixer" / "make Super+T open a different terminal"
- "Move the clock to the right side of the panel" / "make the dock autohide"
- "Show seconds in the clock" / "use a 24-hour clock"
- "Make Caps Lock an extra Escape" / "turn on focus-follows-mouse"
- "Never tile the Calculator window"
- "Put an icon on my desktop that launches ~/apps/MyApp/myapp"
- "Mount my backup drive whenever it's plugged in, even before I log in"
- "Run this script automatically when I log in"

Claude follows the skill's workflows: check the COSMIC version, find the right config key, back up first, write the complete value, and verify the change took effect.

## Install

Clone directly into Claude Code's skills directory:

```bash
git clone https://github.com/andyharless/cosmic-desktop-customizer.git ~/.claude/skills/cosmic-desktop-customizer
```

For a project-local install instead of a global one, clone into `.claude/skills/cosmic-desktop-customizer` inside your project.

## What it won't do without asking

- The drive auto-mount workflow is the only one that changes system files (`/etc/fstab` and a udev rule). Claude backs up `/etc/fstab`, shows you the exact lines, waits for your yes, and you run the change yourself with your own sudo password. An undo script is written alongside.
- Any `sudo apt install` is called out and confirmed first (only needed for optional helpers such as `wl-clipboard`, `libnotify-bin`, `wev`).
- Nothing is edited outside `~/.config/cosmic`, `~/.config/autostart`, `~/.config/mimeapps.list`, `~/.local/share/applications`, `~/.local/share/icons`, or your Desktop folder (apart from backup files written to your home directory, and the auto-mount workflow above). System defaults in `/usr/share/cosmic` are never touched.
- Config is backed up before it's changed, so it can be restored.

## Scope

COSMIC desktop and COSMIC Files behavior: context actions, desktop icons, auto-mounting drives, shortcuts, panel/dock, theme, tiling and window rules, input, autostart, launchers. If you're in a GNOME session on Pop!_OS or Ubuntu, use [gnome-desktop-customizer](https://github.com/andyharless/gnome-desktop-customizer) instead.

## Contributing

Issues and PRs welcome, especially corrections when a COSMIC release renames or reshapes a config key.

## License

MIT — see [LICENSE](LICENSE).
