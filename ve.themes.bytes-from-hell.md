# Bytes from Hell

A molten underworld: lava flows through black crust in glowing channels, heat rises from below, small sparks and ash drift upwards, fire runs around every panel.

A theme for VAST ETHER (1.0.0 or later, plugin API 1.2).

## Use it

1. *Modules & Plugins → Get extensions*, tick **Bytes from Hell theme**, *Install*, then *Activate*.
2. Choose **Bytes from Hell** under *Settings → Appearance → Theme* (or the command palette: “theme”).

## Effects

The effects are drawn by VAST ETHER itself; the theme only picks them (themes are data, never code):

| token | value |
|---|---|
| ambient | `hellfire` (GPU shader: lava, sparks, ash) |
| particles | `none` |
| borders | `flow` |

Switch the animation off under *Settings → Appearance → Animated theme effects*. With *Reduce motion* (or the operating-system setting) the background stands still. The loop pauses while the window is hidden. The background moves on its own: it does not react to the mouse pointer (VAST ETHER 1.0.1 or later), and nothing happens when you click.
