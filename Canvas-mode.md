# Canvas mode

Every folder in Soffit has a freeform Canvas alongside the default card grid. Switch in the folder header (Grid / Canvas).

Canvas mode is the marquee feature: it lets you treat a folder as a spatial workspace. Drop files anywhere, drag them around, scatter sticky notes, zoom into a cluster. Layout persists per folder — not globally — so your Project A canvas and your Project B canvas don't fight.

## What you can put on a canvas

| Item | How |
|---|---|
| **File card** | Drag from the sidebar onto the canvas. Or right-click any grid card → **Add to Canvas**. Or drag a file from Finder. |
| **Sticky note** | Floating `+` button on the canvas. Type freely. Pick from four colours: yellow, pink, blue, green. |

File cards render previews:

- Markdown → live GFM render
- PDF → embedded PDFKit view
- Image (`.png`, `.jpg`, `.heic`, `.gif`, `.tiff`, `.bmp`) → resizable image
- Mermaid (`.mmd`) → rendered diagram
- Other text (`.txt`, `.json`, `.yml`, `.swift`, `.py`…) → monospace excerpt
- Unknown → file-type pill

## Movement and viewport

| Gesture | Effect |
|---|---|
| Drag a card or sticky | Move it (debounced position save — no per-frame disk thrash) |
| Trackpad pinch | Zoom canvas (0.25× to 3.0×) |
| Two-finger drag empty space | Pan the canvas |
| Single click a file card header | Open the file as a tab in the focused pane |
| Double click a file card | Open in Split mode |
| Click an item header's × | Remove from canvas (the file on disk stays put) |

Zoom and pan persist per folder. Reopen the folder, viewport restores.

## How it persists

Canvas state lives in the panel's `state: Data?` blob, which round-trips through `~/Library/Application Support/Soffit/layout.json`.

Per item:

- `position: CGPoint` — top-left in canvas space (independent of zoom)
- `size: CGSize` — defaults: file card 320×260, sticky 220×160
- `kind: file(path)` or `kind: stickyNote(text, color)`

For files: paths are stored relative to the workspace root when possible, absolute as a fallback. So if you rename your workspace folder but keep the structure inside, canvas positions still resolve.

For sticky notes: text and colour live entirely in this blob. There's no underlying file. If you want a permanent note, make a `.md` file and drop it on the canvas instead.

## Performance notes

Drag and pan/zoom mutate in-memory state synchronously, so the visual response is at 60fps.

Behind the scenes:

- The actual JSON encode + disk write is debounced 250ms. A drag of 60 frames produces one save at rest, not 60.
- Discrete ops (add, remove, color change, mode toggle) cancel the debounce and write immediately.
- File card previews load **once**, async, off the main thread, then cache in `@State`. Panning a canvas with 30 file cards triggers zero file reads.

See [Architecture](Architecture#performance-shape) for the pattern.

## Tips

- Spatial memory beats hierarchy for some kinds of work. Use Canvas mode for project hubs, retrospective walls, ideation surfaces, anywhere "where" matters.
- Keep one folder = one workspace concept. Canvas state is per-folder, so duplicating a folder duplicates the layout too (but not vice versa — the canvas blob is in `layout.json`, not the folder itself).
- The canvas is decoration, not data. Removing a card never deletes the underlying file. Removing the folder from your workspace doesn't lose the canvas (it sleeps in `layout.json`); reopening that folder brings the layout back.
- For a quick retrospective: switch a folder to canvas, drop in 4 sticky notes (yellow=keep, pink=stop, blue=start, green=actions), let people add cards.
