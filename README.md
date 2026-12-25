# Organograma da Abadia São Geraldo

An interactive organization chart of Abadia São Geraldo, built as a single HTML file with its pictures in `thumbs/`. The interface and chart content are in Brazilian Portuguese.

## Features

- Horizontal (default) and vertical layouts
- Expand or collapse individual branches, one level at a time, or the whole tree
- Optional upper levels for the prelates ("Expandir prelados")
- Breadcrumb showing the hierarchy line of the selected item and its related links
- Dotted lines for relationships outside the main hierarchy, such as diocesan exemption ("isenção diocesana")
- Zoom, fit to screen and drag to pan
- Light and dark themes, following the system setting until you choose one

## Usage

Download the repository (including `thumbs/`) and open `index.html` in a modern browser. There is nothing to install or build, and the page loads no external libraries.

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

All data is in the block marked `DADOS` in the `<script>` of `index.html`. Each name is written once.

| What | Where |
| --- | --- |
| Hierarchy, names, subtitles | `root`, built with `abade`, `monge`, `unidade` and `pessoa` |
| Subtitles shared by several cards | Constants at the top of the block |
| Abbey name | The `<title>` element |
| Upper levels (Pope and prelates) | `SUP` |
| Line labels | `ISENCAO`, `PROVINCIA`, `CESTAS_NOME` |
| Food basket links | `CESTAS` |

Each item takes a name, a subtitle and optional settings:

- `kids`: items below this one
- `id`: short alias, needed when the code or another item refers to this one
- `link`, `join`, `join2`: connections to another item, given by its `id`
- `cargos`: roles shown as the subtitle, alternating text and `id`
- `curto`: shorter name used inside roles
- `dotted`: an external authority, as `{name, sub}`
- `generic`: placeholder styling
- `foto`: picture on the card, `thumbs/<foto>.jpg` (square, face centered), or a full path if it contains `/`. A missing file leaves the card without a picture

In `SUP`, an entry with `nota` and `ate` shows the note only until that date, based on the viewer's clock.

Renaming an item is safe. Moving one may need a check of both layouts, because some layout adjustments assume the current tree.

## Privacy

The only thing the page stores is the chosen theme, in the browser's `localStorage`.
