# Roma Workspaces

Workspace indicators for the Omarchy bar, in Roman numerals:

```
I  II  III  IV  V
```

Each bar belongs to the monitor it is drawn on. A workspace that holds a
window is drawn heavier, with a line under the numeral. An empty one is
dimmed, and the one that monitor is showing is Roman purple.
Hovering a numeral lists the windows on that workspace. Left click focuses
it on that monitor. Right click opens a menu for how many there should be.

Omarchy gives every monitor workspaces of its own. Hyprland still numbers
them in one sequence, ten per monitor, so the first screen owns 1–10 and
the next owns 11–20. This bar does not show that sequence. Each screen shows
its own, from `I` upward. A line under the numeral marks a workspace with a window on it. The
purple marks the workspace *that screen* is showing, including when the
keyboard is on the other one. With one monitor that is simply `I` upward.
A workspace left behind by a monitor that was
unplugged is listed after the screen's own, for as long as it stays.

Companion to [Roma](https://github.com/SmartALB/omarchy-roma), which does
the same to the clock. Neither needs the other.

## Screenshots

### Active and occupied workspaces

![Current Roma Workspaces bar: workspace I is purple, occupied workspaces are underlined, and empty workspaces are dimmed](preview.png)

The workspace shown on this monitor is **Roman purple**. Underlined, heavier
numerals contain windows; empty workspaces are dimmed.

### A workspace asking for attention

![Rendered attention example: workspace III is red while the active workspace I remains purple](attention-example.png)

**Red** marks a workspace whose window asks for attention; **purple** continues
to mark the workspace shown on this monitor. In normal use the red indicator
pulses until that workspace is shown. With reduced motion it stays solid.

These are renders of the current 1.3.0 widget using the installed theme. The
second image uses a temporary documentation fixture to simulate urgency on
workspace III, captured at full brightness so the status colour is clear.
The installed plugin is not modified for these renders.

## Configuration

**Right click a numeral** — left click is taken, it focuses the workspace.

| Setting | Does | Default |
|---|---|---|
| Workspaces shown | How many of this monitor's workspaces are always in the bar, from `I` upwards (1–10) | 5 |
| Reveal the ones beyond | Keeps a workspace past that count visible while it exists | on |
| Dim the empty ones | Fades workspaces holding no windows | on |
| Highlight attention | Pulses a workspace in red when a window asks for attention | on |

Attention highlighting uses Hyprland's workspace `urgent` flag. The workspace
already shown on that bar's monitor never pulses. With shell animations
disabled, the warning colour remains but the pulse stops. Turning the option
off restores normal colours and dimming immediately. Applications must request
attention themselves (for example, a suitably configured terminal bell);
a notification or a coding agent finishing is not sufficient on its own.

The workspace shown on each monitor is Roman purple (`#B060D0`); a workspace
requesting attention is red (`#EF4444`). Both the numeral and its occupancy
underline follow that colour. These two status colours are independent of
the current theme; other workspaces keep the bar's normal foreground.

Inspired by [Attention Workspaces](https://github.com/tkabalin/omarchy-attention-workspaces).
The implementation keeps Roma's numerals, occupancy marks and click behaviour.

“Workspaces shown” is a floor, not a ceiling. With it at 5 and *Reveal the
ones beyond* on, moving to workspace 7 makes `VII` appear in the bar and
disappear again when the last window leaves it — so the workspace you are
actually on is never missing. Switch that off and the count is literal.

The same settings from the command line:

```bash
omarchy bar set smartalb.roma-workspaces workspaceCount 8 --json
omarchy bar set smartalb.roma-workspaces dimEmpty false --json
```

**Pass `--json`.** Without it the value is stored as a string rather than a
number or boolean. This widget reads both forms correctly, but the JSON form
is what the setting is meant to be, and other tools reading `shell.json`
will expect it.

## Install

```
omarchy plugin add https://github.com/SmartALB/omarchy-roma-workspaces.git --enable
```

It lands in `~/.config/omarchy/plugins/smartalb.roma-workspaces/`, named
after the plugin id rather than the repository. Leaving off `--enable`
installs it disabled so the code can be read first; enable it afterwards
with `omarchy plugin enable smartalb.roma-workspaces`. Either way, restart
the shell once so the QML is picked up:

```
omarchy-restart-shell
```

To use it *instead of* the stock indicators rather than beside them:

```
omarchy plugin disable omarchy.workspaces
```

## Removal

```
omarchy plugin remove smartalb.roma-workspaces
```

That takes the plugin directory and its entry in `shell.json`. Nothing else
is kept anywhere, so nothing else survives.

## What it is

A clone of the built-in `omarchy.workspaces` widget with the labels changed.
Everything that is not about numerals is the built-in behaviour: the grid
turns into a single column when the bar is vertical, each bar shows the
monitor it is drawn on, and focus goes through the same `o.workspaces.focus`
dispatch, aimed at that monitor. The buttons are the bar's own, so they
follow whatever theme is active. The family, the size, and the colours are
the theme's, except for the explicit status colours described above. A workspace
with a window on it is heavier and underlined, and the one that
monitor is showing is purple.

Numerals are computed in classical subtractive form (`IV`, not `IIII`)
rather than looked up in a table. Each monitor is numbered from `I` through
`X`; the default remains five.

Extras include Roman numerals, attention highlighting, configurable count and
dimming, and a tooltip listing the window classes on each workspace,
deduplicated and cut off after three.

## Tests

```bash
test/run-tests.sh
```

The suite checks the version and workspace-range contracts, then executes the
same Roman numeral, setting-coercion, and per-monitor listing functions the
widget imports. It uses Node.js for those behavioural checks; Node.js is
needed only for development, not by the installed widget. It also verifies
that the number control is
non-editable and instantiated only while the settings panel is open, so it
has no paste path and a closed panel cannot react to clipboard changes in the
shared shell process.

## Requires

At runtime, only Hyprland, which Omarchy runs anyway. No helper processes,
additional packages, or network access.

## Support & Zaps

If you find this project useful, sats and Nostr zaps are always appreciated:

- **Lightning / BIP-353:** `₿kiwiappeal50@phoenixwallet.me`
- **Nostr:** [`npub1lg7fsn24xm47yx7yr7xl2wgwjw2wcn06daxtverq068dtgwkd98sf6ge63`](https://njump.me/npub1lg7fsn24xm47yx7yr7xl2wgwjw2wcn06daxtverq068dtgwkd98sf6ge63)

## License

MIT. See [LICENSE](LICENSE).
