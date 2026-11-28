# wacom-map

Run `wacom-map` in a Linux X11 session, then use your mouse to drag diagonally over the part of the screen you want to draw on. The overlay leaves the desktop visible and draws only an outline while you drag. Release to use that region, or press Esc or right-click to cancel. The drag stays on the monitor where it started.

The selector reads the active tablet area from OpenTabletDriver. The Wacom CTL-6100's 216 × 135 mm area gives an exact 8:5 rectangle, with equal horizontal and vertical pixels per millimetre. Selection sizes snap in 8 × 5 pixel increments. If you crop the tablet area in OpenTabletDriver or rotate it by 90°, the selector follows that configuration.

The mapping is applied live. Run `wacom-map --reset` to restore the display mapping and clipping/aspect settings from the saved OpenTabletDriver profile. If you have more than one profile, use `wacom-map --tablet "Wacom CTL-6100"`.

## Requirements

A composited X11 desktop with `xrandr`, Python 3 with GTK 3 and Cairo bindings (`gir1.2-gtk-3.0` and `python3-gi-cairo` on Ubuntu), and a running OpenTabletDriver daemon with the `otd` CLI. The tablet profile must use Artist Mode or Absolute Mode.

Run `./wacom-map` from this directory, or add the executable to your Bash path with a symlink.

```bash
mkdir -p ~/.local/bin
ln -s "$PWD/wacom-map" ~/.local/bin/wacom-map
```
# wacom-screen-mapping-tool-ubuntu
