---
name: cosmic-desktop-customizer
description: Use when customizing the COSMIC desktop on Pop!_OS (or another distro running COSMIC) — COSMIC Files right-click context actions, desktop icons and app launchers, keyboard shortcuts, panel/dock layout and applets, theme and dark mode, tiling and window rules, compositor/input settings, autostart apps. Covers COSMIC 1.x (Pop!_OS 24.04+), which stores settings as RON files under ~/.config/cosmic, not in gsettings/dconf.
---

# COSMIC Desktop Customizer (Pop!_OS)

This skill turns "I want COSMIC to do X" requests into concrete, safe changes, without the user having to dig through COSMIC's source to find the right config key. It targets COSMIC 1.x as shipped on Pop!_OS 24.04 LTS and newer. COSMIC is young and still changing quickly, so check the installed version and the files on disk before relying on any key named here.

## How COSMIC stores settings (read this first)

COSMIC does **not** use gsettings/dconf for its own settings. Each component has a config ID, and each setting is a separate small file holding one [RON](https://github.com/ron-rs/ron) value:

| Location | What it is |
|---|---|
| `/usr/share/cosmic/<config-id>/v1/<key>` | System defaults shipped by packages. Never edit these. |
| `~/.config/cosmic/<config-id>/v1/<key>` | The user's overrides. A key that exists here wins over the system default. This is where changes go. |
| `~/.local/state/cosmic/<config-id>/v1/<key>` | Runtime state (window sizes, recent items). Not settings; leave it alone. |

- `v1` is the config schema version. If a component bumps to `v2`, use whichever version directory the installed component reads (look at what's under `/usr/share/cosmic` and `~/.config/cosmic`).
- A missing user file means "use the default". Deleting a user file is how a single setting is reset.
- COSMIC components watch these files and apply most changes **live**, within a second or so of the file being written. No logout is usually needed.
- The value must be valid RON for the type the component expects: strings in double quotes, enums as bare identifiers (`Top`, `Never`), optionals as `Some(...)`/`None`, structs as `( field: value, ... )`, lists as `[ ... ]`, maps as `{ key: value, ... }`. A file that fails to parse is ignored (the default is used) and the error is only logged, so a typo looks like "nothing happened".
- `gsettings` still exists on Pop!_OS and still affects GNOME/GTK apps running under COSMIC (fonts in GTK apps, `org.gnome.desktop.interface color-scheme`, etc.), but it does not change the COSMIC panel, compositor, shortcuts, or COSMIC apps.

## First step: identify the environment

```
cat /etc/os-release | head -3
echo "$XDG_CURRENT_DESKTOP $XDG_SESSION_TYPE"
dpkg -l | grep -E '^ii\s+(cosmic-(comp|settings|files|panel|session)|pop-de-cosmic) ' | awk '{print $2, $3}'
ls ~/.config/cosmic/
```
`XDG_CURRENT_DESKTOP` should be `COSMIC`. If it's `pop:GNOME` or `ubuntu:GNOME`, the user is in a GNOME session and this skill doesn't apply; use a GNOME skill instead. COSMIC is always a Wayland session.

Package versions look like `1.12.0~1796693201~24.04~9a2e0f5`; the last field is the upstream git commit, which is useful for checking a feature against the source at https://github.com/pop-os (repos `cosmic-comp`, `cosmic-files`, `cosmic-panel`, `cosmic-settings`, `cosmic-settings-daemon`).

To see every setting the user has changed, and every default available:
```
grep -r . ~/.config/cosmic/<config-id>/v1/ 2>/dev/null | head -50
ls /usr/share/cosmic/<config-id>/v1/
```

## Safety boundaries

- Everything this skill changes lives under `~/.config/cosmic`, `~/.config/autostart`, `~/.config/mimeapps.list`, `~/.local/share/applications`, `~/.local/share/icons`, or the Desktop folder (plus backups written to `~`). No `sudo` is needed, except to `apt install` an optional helper (`wl-clipboard`, `libnotify-bin`, `wev`); ask first, naming the package and why. Never edit `/usr/share/cosmic`.
- Back up before editing. For a single key, copy the file (or record that it didn't exist, which means "default"). For a broader change, back up the whole component:
  ```
  tar czf ~/cosmic-backup-$(date +%Y%m%d-%H%M%S)-<config-id>.tgz -C ~/.config/cosmic <config-id>
  # restore: rm -r ~/.config/cosmic/<config-id> && tar xzf <backup>.tgz -C ~/.config/cosmic
  ```
- Prefer the COSMIC Settings app (`cosmic-settings`) when the user would rather click, and say which page the setting is on. Edit files directly when Settings has no control for it, or when the user wants it done for them.
- Write the whole value of a key, not a fragment. Read the current file (or the default from `/usr/share/cosmic`) first, change what's needed, and write the complete value back. This matters most for lists (panel applets, shortcuts, context actions): writing a one-item list replaces the whole list.
- Write files atomically-ish (write a temp file in the same directory, then `mv` it into place), so a component that's watching never reads a half-written file.
- After writing, verify: `cat` the file back, and confirm the effect in the UI. If nothing changed, suspect a RON parse error first (see "When something breaks").
- Don't pick a shortcut that's already bound. Check both the defaults and the user's custom file (see the shortcuts workflow).

## Workflow: right-click actions in COSMIC Files (context actions)

COSMIC Files (`cosmic-files`) has no Templates submenu, no Nautilus-style Scripts folder, and no extension API. Since early-mid 2026 it does have **user-defined context actions**: entries in the right-click menu for selected items, configured in the `context_actions` key. Check it's supported before using it:
```
strings "$(command -v cosmic-files)" | grep -qx RunContextAction && echo supported
```
If it isn't supported, the installed COSMIC Files is too old; tell the user, and fall back to the custom keyboard shortcut or `.desktop` "Open with" workarounds below.

Config file: `~/.config/cosmic/com.system76.CosmicFiles/v1/context_actions`. It's a list of presets:
```ron
[
    (
        name: "Open in VS Code",
        selection: Any,
        confirm: false,
        steps: ["code %F"],
    ),
    (
        name: "Make executable",
        selection: Files,
        confirm: true,
        steps: ["chmod +x %F"],
    ),
    (
        name: "SHA-256 to clipboard",
        selection: Files,
        confirm: false,
        steps: ["sh -c 'sha256sum \"$@\" | wl-copy' sh %F"],
    ),
]
```
Fields (all optional; missing ones take the default):
- `name`: the menu label.
- `selection`: `Any` (default), `Files` (shown only when no folder is selected), or `Folders` (shown only when everything selected is a folder).
- `confirm`: `true` shows a "Run "name"?" dialog listing how many items it'll run on. Use it for anything that modifies or deletes files.
- `steps`: one or more commands, run in order, each parsed like a `.desktop` file's `Exec=` line (not by a shell). Field codes:
  - `%F` / `%U`: all selected paths as separate arguments, in one command. Must be its own argument (`code %F`, not `code=%F`).
  - `%f` / `%u`: one path; the command is run once per selected item.
  - `%%` is a literal `%`.
  - For pipes, redirection, `&&`, or variables, wrap in `sh -c '...' sh %F` and use `"$@"` inside, as in the SHA-256 example.

Behavior to know about:
- Actions appear only when at least one item is selected, after a divider in the item menu. There's no way to add entries to the empty-background menu.
- The command runs detached, with no terminal. To see output, run it in a terminal (`cosmic-term -- sh -c '...; read' sh %F`) or send a notification with `notify-send` (package `libnotify-bin`, not installed by default on Pop!_OS COSMIC). The SHA-256 example needs `wl-copy` (package `wl-clipboard`). Check with `command -v` and ask before any `sudo apt install`. For a GUI program, just launch it.
- The list is read live; COSMIC Files picks up changes without restarting. If the entry doesn't show, check the RON parses (see "When something breaks").
- Built-ins worth knowing so you don't duplicate them: Open in Terminal, Open With (any app), New File/New Folder, Compress/Extract, Show hidden files, Copy path.

"New File from template" requests: there's no Templates feature yet. Options are a context action that copies a template into the selected folder (`selection: Folders`, `steps: ["cp -n /home/<user>/Templates/notes.md %f"]`, which needs an absolute template path since `~` isn't expanded), or Files' built-in New File plus a custom shortcut.

## Workflow: keyboard shortcuts

COSMIC Settings → Keyboard → Keyboard Shortcuts → Custom is the GUI. On disk, shortcuts live in `com.system76.CosmicSettings.Shortcuts/v1/`:

| Key | Role |
|---|---|
| `defaults` (system only, in `/usr/share/cosmic/...`) | The built-in bindings. Read it to check for conflicts. |
| `custom` (user) | User bindings. Merged over the defaults; a user binding for the same key combo wins. |
| `system_actions` (system default + optional user file) | Which command runs for actions like `Terminal`, `Launcher`, `Screenshot`, `HomeFolder`, `WebBrowser`. Override these to change e.g. which terminal Super+T opens. |

`custom` is a map from binding to action:
```ron
{
    (modifiers: [Super, Alt], key: "m", description: Some("Mixer")): Spawn("pavucontrol"),
    (modifiers: [Super], key: "e"): Spawn("cosmic-files"),
    (modifiers: [Super], key: "b"): Disable,
}
```
- `modifiers`: any of `Super`, `Ctrl`, `Alt`, `Shift`. An empty list `[]` is allowed (e.g. for `Print` or function keys).
- `key`: an xkb keysym name: lowercase letters (`"m"`), digits, `"Return"`, `"space"`, `"Print"`, `"F5"`, `"Left"`, `"slash"`, `"XF86AudioRaiseVolume"`, etc. (Run `wev` (package `wev`) and press the key, or check `/usr/include/xkbcommon/xkbcommon-keysyms.h` for exact names if unsure.)
- `description`: optional label shown in Settings for custom bindings.
- Actions: `Spawn("command line")` runs a command; `Disable` turns off a default binding that uses the same combo; `System(Terminal)`, `System(Launcher)`, `System(Screenshot)` etc. run a system action; plus window-management actions copied from `defaults` (`Close`, `Maximize`, `Focus(Left)`, `Workspace(3)`, `MoveToWorkspace(3)`, `ToggleTiling`, ...). Copy action names from the `defaults` file rather than guessing.

Steps:
1. Check for conflicts in both files:
   ```
   grep -n 'modifiers: \[Super, Alt\], key: "m"' /usr/share/cosmic/com.system76.CosmicSettings.Shortcuts/v1/defaults ~/.config/cosmic/com.system76.CosmicSettings.Shortcuts/v1/custom 2>/dev/null
   ```
   Modifier order in existing files may differ (`[Alt, Super]`); grep for the key and eyeball the modifiers if there's any doubt.
2. Back up `custom` if it exists, read it, add the new entry to the map, write the whole map back. If it doesn't exist, create it with just the new entry.
3. The compositor applies it live. Press the shortcut to verify.

To change what a system action launches (e.g. make Super+T open Ghostty), copy `/usr/share/cosmic/com.system76.CosmicSettings.Shortcuts/v1/system_actions` to the user directory only if it doesn't exist yet, then edit just that entry (`Terminal: "ghostty",`). The user file is merged over the system one, so keeping just the changed entries is also fine.

## Workflow: panel and dock

Panels are listed in `com.system76.CosmicPanel/v1/entries` (normally `["Panel", "Dock"]`). Each one has its own config ID, `com.system76.CosmicPanel.<Name>/v1/`, with keys including:

| Key | Values |
|---|---|
| `anchor` | `Top`, `Bottom`, `Left`, `Right` |
| `size` | `XS`, `S`, `M`, `L`, `XL`, or `Custom(n)` |
| `autohide` | `Never`, `OnOverlap` (intellihide), or `Always` |
| `autohide_behavior` | `(wait_time: 1000, transition_time: 200, handle_size: 4, unhide_delay: 200)` (timings in ms) |
| `expand_to_edges` | `true` (full-width bar) / `false` (floating) |
| `anchor_gap`, `margin`, `opacity`, `spacing`, `exclusive_zone` | numbers/bools |
| `border_radius`, `padding` | numbers. Newer builds rename these to `border_radius_override` / `padding_override` (`Some(n)` or `None`); use whichever name the panel's existing files use. |
| `output` | `All`, `Active`, or `Name("eDP-1")` (monitor names from `cosmic-randr list`) |
| `plugins_wings` | `Some(([left applets], [right applets]))` |
| `plugins_center` | `Some([center applets])` |

Applets are referred to by their app ID. List what's installed:
```
grep -l '^X-CosmicApplet=true' /usr/share/applications/*.desktop ~/.local/share/applications/*.desktop 2>/dev/null | xargs -n1 basename | sed 's/\.desktop$//'
```
For example, moving the clock to the right: remove `"com.system76.CosmicAppletTime"` from `plugins_center` and add it to the right-hand list in `plugins_wings`. Write both keys with their complete values. The panel reloads live.

Adding a whole new panel: add a name to `entries` and create a `com.system76.CosmicPanel.<Name>/v1/` directory, copying every key from an existing panel and then changing them. Settings → Desktop → Panel / Dock is usually easier for this.

## Workflow: theme, dark mode, appearance

- Dark/light: `com.system76.CosmicTheme.Mode/v1/is_dark` (`true`/`false`). `auto_switch` (`true`/`false`) follows sunrise/sunset.
- Accent color, window hints, corner roundness, custom colors: these live in `com.system76.CosmicTheme.Dark.Builder` / `Light.Builder` and are large structs. Use Settings → Desktop → Appearance for these. Editing the builder files by hand is error-prone, and the derived `com.system76.CosmicTheme.Dark` / `Light` themes are generated from them.
- Interface density and header bar size: `com.system76.CosmicTk/v1/interface_density` (`Compact`, `Standard`, `Spacious`) and `header_size`.
- Window title-bar buttons: `com.system76.CosmicTk/v1/show_minimize` and `show_maximize` (`true`/`false`).
- Fonts and icon theme: use Settings → Desktop → Appearance. Don't guess key names for these; if the user wants them scripted, set them once in Settings and look at which files under `~/.config/cosmic` changed.
- GTK/GNOME apps: `com.system76.CosmicTk/v1/apply_theme_global` (Settings → Appearance, "apply theme to GNOME apps") makes COSMIC write its colors into the GTK config. GTK apps' fonts and scaling are still governed by `gsettings` keys under `org.gnome.desktop.interface`.
- Wallpaper: Settings → Desktop → Wallpaper, or `com.system76.CosmicBackground/v1/all` (when `same-on-all` is `true`). The value is a struct including `source: Path("/abs/path.jpg")`; read the existing value and change only the path.
- Clock: `com.system76.CosmicAppletTime/v1/military_time` (`true` = 24-hour), `show_seconds`, `show_date_in_top_panel` (all `true`/`false`), and `first_day_of_week` (0 = Monday ... 6 = Sunday).

## Workflow: tiling, windows, and input

Compositor settings live under `com.system76.CosmicComp/v1/`. Common keys:

| Key | Example value |
|---|---|
| `autotile` | `true` (tile new windows) |
| `autotile_behavior` | `Global` or `PerWorkspace` |
| `active_hint` | `true` (outline around the focused window) |
| `focus_follows_cursor` | `true`; plus `focus_follows_cursor_delay` (ms) |
| `cursor_follows_focus` | `true` |
| `edge_snap_threshold` | `0` disables edge snapping |
| `cursor_size` | `Some(32)` |
| `xkb_config` | struct: `layout: "us,de"`, `options: Some("caps:escape,grp:alt_shift_toggle")`, `repeat_delay`, `repeat_rate` |
| `input_touchpad` / `input_default` | structs (`natural_scroll`, `tap_config`, `click_method`, acceleration). Read the current value first; nested `Some((...))` is easy to get wrong. |
| `workspaces` | struct with `workspace_mode` (`OutputBound`/`Global`) and `workspace_layout` (`Vertical`/`Horizontal`) |

Keyboard options are the most common request (Caps Lock as Escape/Ctrl, Compose key, layout switching). Use standard xkb option names (`man 7 xkeyboard-config`). Settings → Keyboard covers many of them.

Floating exceptions (windows that should never tile): `com.system76.CosmicSettings.WindowRules/v1/tiling_exception_custom`, a list of
```ron
[
    (appid: "org.gnome.Calculator", title: ".*", enabled: true),
]
```
`appid` and `title` are regexes. The defaults (`tiling_exception_defaults`) are in `/usr/share/cosmic`. Find an app's ID with `cosmic-settings` → Windows → floating window exceptions, or from the app's `.desktop` filename / `StartupWMClass=`.

Displays (resolution, scale, arrangement): Settings → Displays is the safest route. `cosmic-randr list` shows outputs and modes; `cosmic-randr mode <output> <w> <h> --scale 1.25` and `cosmic-randr position ...` change them (see `cosmic-randr --help`). Confirm with the user before changing a display from the CLI, since a bad mode can leave a screen blank, and check after a re-login that the change persisted.

## Workflow: autostart applications

COSMIC uses systemd's XDG autostart generator, so standard autostart `.desktop` files work. Drop one in `~/.config/autostart/`:
```
[Desktop Entry]
Type=Application
Name=My Startup Task
Exec=/path/to/command
```
- Don't add `OnlyShowIn=GNOME;` (it'd be skipped under COSMIC). Use `OnlyShowIn=COSMIC;` to make it COSMIC-only.
- To disable an autostart entry from `/etc/xdg/autostart`, copy it to `~/.config/autostart/` and add `Hidden=true`.
- Each entry becomes a user service named `app-<name>@autostart.service`. Check status and logs with:
  ```
  systemctl --user list-units 'app-*@autostart*'
  journalctl --user -u 'app-<name>@autostart.service' -b
  ```
- Takes effect at next login. To test without logging out: `systemctl --user daemon-reload && systemctl --user start 'app-<name>@autostart.service'`.
- Settings → Applications → Startup Applications is the GUI, (present in COSMIC 1.12).

## Workflow: app launchers and default apps

- Custom launcher entries (to show in the app library/launcher, pin to the dock, or appear in "Open With"): put a `.desktop` file in `~/.local/share/applications/`, then `update-desktop-database ~/.local/share/applications`. For "Open With", include `MimeType=` and an `Exec=` with `%F` or `%U`.
- Pinned dock apps: `com.system76.CosmicAppList/v1/favorites`, a list of app IDs (the `.desktop` filename without `.desktop`).
- Default apps: `xdg-mime default <app>.desktop <mime/type>` (writes `~/.config/mimeapps.list`); Settings → Applications → Default Applications is the GUI.

## Workflow: desktop icons (launchers on the desktop)

COSMIC draws the desktop with COSMIC Files (the `cosmic-files-applet` process), which shows whatever is in the XDG Desktop folder. A desktop icon for an app is a `.desktop` file in that folder.

1. Find the Desktop folder (don't assume `~/Desktop`; it's translated in some locales), and check desktop content is turned on:
   ```
   grep XDG_DESKTOP_DIR ~/.config/user-dirs.dirs
   cat ~/.config/cosmic/com.system76.CosmicFiles/v1/desktop 2>/dev/null   # want show_content: true
   ```
   `show_content` defaults to `true`. If it's `false`, the desktop shows no files at all (Settings → Desktop → Desktop shows the same options); changing it is a `desktop` struct edit, so keep the other fields (`grid_spacing`, `icon_size`, `show_mounted_drives`, `show_trash`) as they are.
2. Write the launcher to `~/.local/share/applications/<app-id>.desktop` first, so the app also shows in the launcher and app library and can be pinned to the dock. Then copy it to the Desktop folder. Don't overwrite an existing file with the same name there.
   ```
   [Desktop Entry]
   Type=Application
   Name=My App
   Exec="/home/<user>/apps/MyApp/myapp" %F
   Path=/home/<user>/apps/MyApp
   Icon=myapp
   Terminal=false
   StartupNotify=true
   StartupWMClass=MyApp
   Categories=Development;
   ```
   - Use absolute paths. `~` and `$HOME` are not expanded in `Exec=`, `Path=` or `Icon=`. Quote an `Exec=` path that contains spaces.
   - `%F` lets files be dropped on the icon or opened with the app. Leave it out for apps that don't take file arguments.
   - `StartupWMClass` should match the window's app ID, or the dock shows a second, generic icon for the running window. For Electron apps it's usually the `productName` (or `desktopName`) from the app's `package.json`. If the app ships a `.desktop` file of its own, copy the value from there.
   - Check it: `desktop-file-validate <file>` (hints are fine; errors aren't), then `update-desktop-database ~/.local/share/applications`.
3. Icons: `Icon=` takes either an absolute path to a PNG/SVG, or a theme icon name. For a name, put the image at `~/.local/share/icons/hicolor/<size>x<size>/apps/<name>.png` (or `scalable/apps/<name>.svg`). Where to find an image for an app that was unpacked from a tarball:
   - Look in the app folder for `*.png`, `*.svg`, `*.ico` (`find <dir> -maxdepth 4 -iname '*.png' -o -iname '*.svg' -o -iname '*.ico'`). Electron apps often have `resources/app.asar.unpacked/icon.ico` or `resources/app/*.png`.
   - A Windows `.ico` file often has a 256×256 PNG stored inside it. That frame can be written out as-is with a few lines of Python (read the 6-byte header and 16-byte directory entries; a frame whose data starts with `\x89PNG` is a complete PNG). No ImageMagick needed.
   - If there's no image, use a generic theme icon such as `application-x-executable`.
4. COSMIC Files opens a `.desktop` file by launching the app. It doesn't require the file to be executable and shows no "trust this launcher" prompt. `chmod +x` is still worth doing for other file managers. A plain executable (not a `.desktop` file) on the desktop also runs when opened; if it isn't executable, Files offers "Set as executable and launch".
5. Verify: the icon should appear on the desktop within a second or two. Ask the user to double-click it, and to check the running window groups with the right dock icon (if not, fix `StartupWMClass`).

Things to point out:
- If the app later updates into a different folder (some tarballs unpack to a versioned directory), the `Exec=` and `Path=` lines need updating.
- Filenames on the desktop are visible to anyone who can see the screen. If one looks like a secret (an API key or a token such as `ghp_...`), tell the user without repeating the value.

## When something breaks

- **A change had no effect.** Most likely the RON didn't parse, or the key or value name is wrong. Check the logs from the right component:
  ```
  journalctl --user -b --since '-5 min' | grep -iE 'cosmic|config' | tail -30
  ```
  Compare the file's shape with the default in `/usr/share/cosmic/...` or a value written by Settings. Common mistakes: single quotes instead of double, a bare string for an `Option` (needs `Some("...")`), a struct written as a map, a missing comma.
- **Reset one setting:** delete the user file (`rm ~/.config/cosmic/<id>/v1/<key>`). The default applies.
- **Reset a component:** restore the tarball backup, or move `~/.config/cosmic/<id>` aside (explain first that this drops every customization in that component).
- **The panel is gone or broken:** `pkill cosmic-panel` (cosmic-session restarts it). If it keeps crashing, restore the panel config backup.
- **COSMIC Files is acting up:** close all windows (`pkill cosmic-files`) and reopen. Run `RUST_LOG=debug cosmic-files` in a terminal to see config and context-action errors.
- **Shortcuts stopped working after an edit:** a parse error in `custom` drops all custom shortcuts (the defaults still work). Fix or restore the file.
- **Desktop is unusable:** switch to a TTY (Ctrl+Alt+F3), log in, restore the backup or move the offending `~/.config/cosmic/<id>` aside, then `loginctl terminate-user $USER` or reboot.
