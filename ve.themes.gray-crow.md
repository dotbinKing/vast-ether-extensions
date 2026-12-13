# Gray Crow

Grey dusk behind the panels: bare trees stand in the fog, a crow sits on a dead branch and now and then opens its eyes or leans forward, black feathers fall slowly. Melancholic and dark, easy on the eyes.

A theme for VAST ETHER (1.0.0 or later, plugin API 1.2).

## Use it

1. *Modules & Plugins → Get extensions*, tick **Gray Crow theme**, *Install*, then *Activate*.
2. Choose **Gray Crow** under *Settings → Appearance → Theme* (or the command palette: “theme”).

## Effects

The effects are drawn by VAST ETHER itself; the theme only picks them (themes are data, never code):

| token | value |
|---|---|
| ambient | `crow` (scene: dusk, fog, bare trees, the crow, distant flocks) |
| particles | `none` (the scene drops its own black feathers) |
| borders | `none` |
| backdrop | `3px` (the scene stays visible through the panels) |

Switch the animation off under *Settings → Appearance → Animated theme effects*. With *Reduce motion* (or the operating-system setting) the background stands still. The loop pauses while the window is hidden. Nothing follows the mouse pointer and nothing happens when you click.
