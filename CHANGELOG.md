# Changelog

## Unreleased

- Fixed: a window that was minimized, or hidden with its app, while landfall started did not get its saved tile or its `scrolling_width` when it came back.

## 0.6.0 (2027-01-01)

- Added: in the scrolling layout, three fingers on the trackpad move the strip sideways. Add `gesture = 3, horizontal, scrollMove` to your config to turn it on. New configs have it.

## 0.5.3 (2027-01-01)

- Fixed: after a restart or an update, the scrolling layout could leave the focused window outside the view.
- Fixed: after quick focus changes between two windows of one app, the keyboard could stay in a window outside the view.

## 0.5.2 (2027-01-01)

- An update keeps the Accessibility permission, because releases now have a signature of their own. This update still needs it once more: remove landfall from the list with the minus button, run `landfall service restart` and turn it on again.
- Fixed: with quick steps in the scrolling layout, a column that came into view slid over the one beside it. Columns now stay side by side, however fast the keys come.
- Windows of one app move together. Two browser windows used to take turns, so each of them stood still on every second refresh.
- Windows start to move before the focus changes, and a slow focus change no longer stops them on the way.
- Animations run on the time of the display, so every refresh moves a window by an even step. The pause after the first frame is gone.
- Fixed: a terminal got its size again on every frame, and it could flash for a moment after every move.
- Fixed: tabs between words in a window rule could make landfall ignore it.
- Fixed: a title such as “Mismatch: fichier introuvable” could stop a window rule from loading.
- Fixed: an escaped double quote could split a batch command at a semicolon inside its argument.

## 0.5.1 (2027-01-01)

- Fixed: after a fullscreen video, windows of other workspaces moved to the current one, and the tiles changed their order. Windows now keep their workspace and tile while macOS shows another Space.
- Fixed: a window that left native fullscreen could stay beside its tile, because its animation stopped at the first frame.
- Fixed: a window that enters native fullscreen keeps the keyboard, and mouse movement does not end the fullscreen.

## 0.5.0 (2026-12-31)

- Fixed: windows stopped for half a second in the middle of a slide, at random. landfall asked macOS for the corner radius of a window in a way that could block for exactly 500 ms.
- Fixed: keys and animations no longer wait for the borders. When macOS is slow to draw one, only the border is late.
- Fixed: after quick focus keys the focus could jump back, and the scrolling layout scrolled back with it.
- Fixed: a request to focus another window of the same app was sometimes lost.
- Fixed: a tile that gets the focus by key or by mouse movement no longer covers a floating window. A click still brings the tile to the front.
- Windows slide more evenly while the focus changes, because landfall lists the windows of an app after the motion.
- Changed: when a key has several binds, all of them run, in the order of the config. This is what Hyprland does. Before, only the last one ran.
- Added: `unbind = MODS, key` and `unbind = all`, in the config and with `landfall keyword`.
- Every `bindm` can have its own modifiers. Before, all of them used those of the first one.
- `move` rules take `100%-20`, `100%-w-20`, `cursor x y` and `onscreen`. A position landfall cannot read leaves the window where it opened.
- `match:initial_class` and `match:initial_title` work in window rules.
- Fixed: after a restart, a workspace of an unplugged display is on screen again if it was before.
- Fixed: two displays could show the same workspace when one came back at the moment another was replaced.
- Fixed: Option+right click did nothing in apps when only Option+left drag was bound.
- Fixed: a command with window rules in front, such as `exec, [workspace 2 silent] kitty`, starts. The rules are ignored.
- Fixed: with the login service, commands from binds start in your home folder and not in `/`. Run `landfall service install` again to get this.
- Fixed: `##` in the config stands for one `#`. Before, everything after it was cut off.
- Fixed: a window rule with a broken regex is reported. Before, it loaded and never matched. This includes a `match:` rule whose regex is cut at a comma.
- Fixed: `bindmd`, a mouse bind with a description, works.
- Fixed: a `workspace` rule with a very large number no longer picks another workspace.
- Fixed: in the master layout, `mfact -0.05` works at once after `mfact +0.05` has reached the limit.
- Fixed: `getoption -j` answers valid JSON for `scrolling:direction` and `scrolling:explicit_column_widths`.
- Fixed: a maximized window has `"fullscreen": 1` in the JSON replies. Before, it had 2, like a fullscreen window.
- Fixed: `landfall stats -j` works, like `landfall -j stats`.
- Fixed: a refused dispatcher names the reason. Before, a bad argument was reported as an unknown dispatcher, and `workspace 500` answered `ok` and did nothing.
- Fixed: a command fails with exit code 1 when landfall ends before it answers. Before, it printed an empty line and reported success.
- Fixed: `landfall service status` says when landfall runs but does not answer.
- Fixed: a command sent while landfall waits for Accessibility permission fails with exit code 1. Before, it printed the notice and reported success.
- [Watch the 24-second intro](https://github.com/akunbeben/landfall/releases/download/v0.5.0/demo.mp4) to see how the scrolling layout works.

## 0.4.1

Never published. Its changes are part of 0.5.0.

## 0.4.0 (2026-12-30)

The first release under the name landfall.

- Install, update and uninstall with one command. Nothing but macOS is needed.
- `landfall service install` starts landfall at login and after a crash. `status`, `restart` and `uninstall` go with it.
- Without Accessibility permission landfall now waits and starts once it is allowed. Before, it stopped with an error.
- `landfall --version` shows the version without a running landfall.
- `landfall --help` prints to standard output, so it can be piped.
- An empty `LANDFALL_CONFIG` or `XDG_STATE_HOME` counts as not set.
- The command is `landfall`, the config is `~/.config/landfall/landfall.conf`, and the environment variables start with `LANDFALL_`.
- landfall has a license: MIT.
- Fixed: with another display below, a window at the bottom of the screen could stay a little taller than its tile. This happened after a double-click on its title bar and after small resize steps.
- Releases are built and tested by a public workflow. Their files carry a build attestation.

## 0.3.0 (2026-12-30)

- Windows return to their workspace, tile and size after a restart. An app that is relaunched within a minute of the start gets its old place too.
- Fixed: a display that is plugged in or unplugged is noticed at once.
- Fixed: a border that macOS moves during a display change returns to its window.

## 0.2.0 (2026-12-30)

- Workspaces can be bound to a display with `workspace = r[1-3], monitor:primary` and `monitor:secondary`.
- Fixed: a display that comes back gets its workspaces and windows back.
- Fixed: windows return to their places after macOS moves them during a display change.
- Fixed: the border no longer disappears behind the focused window after a click, and it follows a window dragged by its title bar.

## 0.1.0 (2026-12-30)

- First release, with dwindle, master and scrolling layouts, `hyprland.conf` syntax, special workspaces, window rules, borders and a command line like `hyprctl`.
