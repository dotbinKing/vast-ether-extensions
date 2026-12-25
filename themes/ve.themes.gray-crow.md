# Gray Crow

A foggy evening behind the panels: bluish anthracite, bare trees in drifting mist, a crow on a dead branch that now and then opens its eyes or leans forward, black feathers falling slowly. Since 1.2.0 the panels let the crow through. Melancholic and dark, easy on the eyes.

A theme for VAST ETHER (1.0.0 or later, plugin API 1.2; the mist and the evening light come with 1.4.0).

## Use it

1. *Modules & Plugins → Get extensions*, tick **Gray Crow theme**, *Install*, then *Activate*.
2. Choose **Gray Crow** under *Settings → Appearance → Theme* (or the command palette: “theme”).

## Effects

The effects are drawn by VAST ETHER itself; the theme only picks them (themes are data, never code):

| token | value |
|---|---|
| ambient | `crow` (scene: evening, drifting mist, bare trees, the crow, distant flocks) |
| particles | `none` (the scene drops its own black feathers) |
| borders | `none` |
| backdrop | `1px` (the scene stays visible through the panels) |

Switch the animation off under *Settings → Appearance → Animated theme effects*. With *Reduce motion* (or the operating-system setting) the background stands still. The loop pauses while the window is hidden. Nothing follows the mouse pointer and nothing happens when you click.
