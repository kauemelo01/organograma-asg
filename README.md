# Organograma da Abadia São Geraldo

An interactive organization chart of Abadia São Geraldo, built as a single self-contained HTML file. The interface and chart content are in Brazilian Portuguese.

## Features

- Horizontal (default) and vertical layouts
- Expand or collapse individual branches, one level at a time, or the whole tree
- Optional upper levels for the prelates ("Expandir prelados")
- Breadcrumb showing the hierarchy line of the selected item and its related links
- Dotted lines for relationships outside the main hierarchy, such as diocesan exemption ("isenção diocesana")
- Zoom, fit to screen and drag to pan
- Light and dark themes, following the system setting until you choose one

## Usage

Download the repository and open `index.html` in a modern browser. There is nothing to install or build, and the page loads no external libraries.

To publish it with GitHub Pages, enable Pages in the repository settings. The chart will be served at `/index.html` at the root.

## Controls

| Button or action | Effect |
| --- | --- |
| Click a card | Select it and open or close its branch |
| `☾ Modo escuro` / `☀ Modo claro` | Switch theme |
| `↓ Modo vertical` / `→ Modo horizontal` | Switch layout |
| `Expandir prelados` / `Recolher prelados` | Show or hide the upper levels |
| `↓ Descer um nível` / `↑ Subir um nível` | Open or close one level |
| `Expandir tudo` / `Recolher tudo` | Open or collapse everything |
| `−` / `+` / `Ajustar` | Zoom out, zoom in, fit to screen |
| Mouse wheel | Zoom at the cursor |
| Shift + mouse wheel | Scroll |
| Drag the background (mouse) | Pan |

## Editing the chart

All data lives in the `<script>` block of `organograma.html`.

| What | Where |
| --- | --- |
| Hierarchy | `root`, built with `n(name, type, children, extra)` |
| People without sub-items | `p(name)` |
| People's roles | `funcoes` |
| Upper levels (Pope and prelates) | `SUP` |
| Food basket ("cestas básicas") links | `CESTAS` |

`type` (0 to 3) sets the card's accent color. The `extra` object accepts:

- `sub`: subtitle
- `link`, `join`, `join2`: connections to another unit, given by its exact name
- `dotted`: an external authority, as `{name, sub}`
- `generic`: placeholder styling

Some subtitles are assigned after the tree is built and override `sub`. This applies to roles in `funcoes` and to certain units.

In `SUP`, an entry with `nota` and `ate` shows the note only until that date, based on the viewer's clock.

### Renaming or moving units

Several connections and layout adjustments look up cards **by name**, and some assume their current position in the tree. After renaming or moving a unit, search the script for its old name, including shortened forms such as `"Dom Plácido"`. Then check both layouts with everything expanded and collapsed.

## Privacy

The only thing the page stores is the chosen theme, in the browser's `localStorage`.
