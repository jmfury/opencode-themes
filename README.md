# OpenCode Themes

OpenCode themes ported from the [Copper Valley](https://github.com/jmfury/zed-themes) and [Royal Gorge](https://github.com/jmfury/zed-themes) Zed themes.

| Theme file | Source | Mode |
| --- | --- | --- |
| `copper-valley-dark.json` | Copper Valley (dark) | dark |
| `copper-valley-light.json` | Copper Valley Light (light) | light |
| `royal-gorge-dark.json` | Royal Gorge Dark (dark) | dark |
| `royal-gorge-light.json` | Royal Gorge Light (light) | light |

Note: the upstream `copper-valley-dark.json` in the zed-themes repo also embeds a stale, mislabeled "Noctalia Oxide Light" theme (with no matching file); it is intentionally not ported. The canonical light theme is `copper-valley-light.json`.

## Install

Copy the files you want into your global themes directory:

```bash
cp *.json ~/.config/opencode/themes/
```

Then restart OpenCode and select one via `/themes` (the filename, without `.json`, is the theme name).

Alternatively, copy into `.opencode/themes/` in a project for project-local themes.
