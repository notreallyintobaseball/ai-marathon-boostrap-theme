# Marathon Bootstrap Theme

Unofficial fan-made Bootstrap 5.3 theme inspired by the neon-on-black look of Bungie's Marathon. Not affiliated with Bungie.

[Preview](https://notreallyintobaseball.github.io/ai-marathon-boostrap-theme/)

## Use

Load it after Bootstrap and set dark mode on the root element:

```html
<html data-bs-theme="dark">
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<link href="marathon-theme.css" rel="stylesheet">
```

Open `index.html` for a component demo.

## Palette

| Role | Name | Hex |
| --- | --- | --- |
| Background | Void | `#0a0a0b` |
| Primary | Acid | `#c8ff00` |
| Secondary | Magenta | `#ff2a8a` |
| Info | Cyan | `#00e0ff` |
| Warning | Flare | `#ff5a1f` |
| Accent | Violet | `#8a5cff` |

Extras: `.text-acid`, `.bg-magenta` (and the other palette names), `.mt-label`, and `.mt-glitch` (needs a matching `data-text` attribute).

The palette is an interpretation of the game's style, not sampled from official assets. Edit the `--mt-*` variables at the top of the CSS to tune it.
