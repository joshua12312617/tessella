# Tessella

[Open the pattern studio](https://joshua12312617.github.io/tessella/) · [View an example SVG](examples/example-pattern.svg)

Draw a motif once and see how translations, reflections and rotations turn it into a repeating pattern. Tessella renders in the browser with JavaScript and Canvas. You can export the result as a vector SVG or a PNG.

[![JavaScript](https://img.shields.io/badge/javascript-ES6%2B-blue)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

[![Tessella showing the Moroccan Star preset tiled in a three-by-three preview with p4m symmetry](docs/pattern-studio.png)](https://joshua12312617.github.io/tessella/)

*To match the preview, click **Presets** until **Moroccan Star** appears. Set **Tile size** to 220 and uncheck **Show fundamental domain**. Each click picks a preset at random.*

## Make your first pattern

1. Select **Spiral** and choose **p1**. Each tile contains one copy of the motif.
2. Switch to **p4**, then **p4m**. The first adds quarter-turns. The second adds reflections, giving eight transformed copies per tile.
3. Choose a palette or set a hue and harmony scheme and select **Apply**.
4. Adjust **Tile size**, **Stroke width** and **Density**. Toggle **Show fundamental domain** to see the region that generates the pattern.
5. Choose **Export SVG** or **Export PNG**. The shaded guide stays out of both downloads.

To use your own shape, select **Draw your own motif**, drag one continuous stroke across the canvas, then toggle drawing off. Strokes wrap across tile boundaries. A new stroke replaces the previous one. Selecting a generated motif or changing density returns to procedural drawing.

## Pick a symmetry group

Tessella implements six of the 17 wallpaper groups on a square grid.

| Group | Transformations | Copies per tile |
| --- | --- | ---: |
| `p1` | Translation only | 1 |
| `p2` | Half-turn | 2 |
| `pm` | Reflection across one axis | 2 |
| `pmm` | Two perpendicular mirrors and a half-turn | 4 |
| `p4` | Quarter-turns | 4 |
| `p4m` | Quarter-turns and reflections | 8 |

## Save and export

- **Save design** and **Load** use one local browser slot. Many edits also save automatically. Export a design you want to keep before using **Randomize** or **Presets**.
- **SVG** defines a reusable `<pattern>` and fills a four-by-four area. Open [Moroccan Star](examples/example-pattern.svg) to inspect the exported structure.
- **PNG** contains four tiles across and four down. A tile size of 120 px produces a 480 × 480 px image. In `p4m` mode the downloads are `tessella-p4m.svg` and `tessella-p4m.png`.

## Run locally

Serve the checkout with any static server. For example, with Git and Python 3 installed, run the following commands and open <http://127.0.0.1:8000/>.

```sh
git clone https://github.com/joshua12312617/tessella.git
cd tessella
python -m http.server 8000 --bind 127.0.0.1
```

No build or package installation is required. Stop the server with `Ctrl+C`.

## Code and tests

[theory.js](js/theory.js) defines the groups, motifs, palettes and stroke wrapping. [tile-engine.js](js/tile-engine.js) draws the preview and PNG, [svg-export.js](js/svg-export.js) builds the SVG, and [app.js](js/app.js) connects the controls and storage.

Run the [geometry and export tests](tests/theory.test.js) from the repository root with a recent Node.js release (tested with Node 24).

```sh
node --test tests/theory.test.js
```

## License

[MIT](LICENSE)
