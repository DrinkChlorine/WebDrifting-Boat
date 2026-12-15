# Drift Web

A little boat animation for the browser. A wooden boat drifts on the water while biomes slide past, with a day/night cycle running every 20 minutes.

One file, no build step, no dependencies. Open it and it runs.

## Run

Open `index.html` in a browser.

Or serve it, which is what you want when loading it from a phone:

```
python -m http.server 8000
```

Then open `http://<your-ip>:8000/`.

## Controls

The buttons sit at the bottom of the screen and stay out of the way.

- **Tap the screen** to show them; they fade after three seconds of no input
- **While hidden the buttons take no input** — a tap only brings them back
- **Double-click** (desktop) or **double-tap** (touch) toggles fullscreen

| button | effect |
| --- | --- |
| 暂停 / 继续 | pause or resume |
| 20 分钟 / 天 | switch between the 20-minute day and a 24-hour real-time day |
| 全屏 / 退出全屏 | enter or leave fullscreen |

## Clock

Same as the terminal version. One day runs every 20 minutes; the second option locks the day to the local wall clock. The starting time is whatever the time is on the machine right now.

## Terrain

Same five-noise classifier as the terminal version, over 52-column segments:

- continentalness picks ocean / coast / inland
- temperature picks frozen through hot
- humidity picks dry or wet
- erosion picks flat ground or hills
- weirdness picks the variant

A random seed is drawn on every load. Terrain names, heights and the colour pipeline were checked against the Python version and match; the seeds themselves do not, because the web port uses a small PRNG instead of Python's Mersenne Twister. Pass `?seed=N` to pin one in the URL.

## URL parameters

| parameter | effect |
| --- | --- |
| `?seed=N` | use a fixed world seed |

## Compatibility

| browser | fullscreen |
| --- | --- |
| desktop Chrome / Firefox / Edge | works — button or double-click |
| Android Chrome | works — button or double-tap |
| iPhone Safari | the Fullscreen API is not available for pages; the button shows a hint instead. Use **Share → Add to Home Screen** — the page carries the standalone meta tags, so launching it from the home screen runs without browser chrome |

## Files

| file | role |
| --- | --- |
| `index.html` | everything: renderer, world, biomes, scene drawing, controls |

## Rendering notes

The scene is a grid of character cells, the same grid the terminal version draws into. Instead of emitting ANSI escapes, each cell's glyph is drawn on a `<canvas>`:

| glyph | drawn as |
| --- | --- |
| `█` | filled rectangle |
| `·` | small square |
| `─` | horizontal bar |
| `*` / `+` | strokes |

Nothing depends on a font being present, so the layout does not shift between platforms. The grid follows the window: columns come from the width, rows follow from a 2:1 cell ratio.

Background fills are batched into runs of one colour per row, and cell edges are rounded once rather than per cell, so adjacent cells stay flush without seams.

## Related

This is a port of [Drifting-Boat](https://github.com/DrinkChlorine/Drifting-Boat), the terminal version. The sky and light keyframes, the sun and moon arc, the terrain noise and the biome classifier are ported from it function by function.

Not ported: audio. The terminal version can loop a `media/bgm.mp3`; this page has no music.

## License

GPL-3.0. See [LICENSE](LICENSE).

Copyright (C) 2026 DrinkChlorine
