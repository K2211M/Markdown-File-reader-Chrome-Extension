# Markdown Studio

A full-featured Markdown editor and viewer, built as a Chrome extension. Split view, KaTeX math,
slash commands, a table builder, direct save-to-disk, and more — with nothing gated behind a paywall
or tier.

Works two ways:
- **As an app** — open a new tab from the toolbar icon and write from scratch.
- **As a live editor** — navigate to any `.md` / `.markdown` / `.mdx` / `.mkd` file (including local
  `file://` paths) and it automatically replaces the browser's raw-text view with the full editor.

## Features

- **Split / editor-only / preview-only** views with a draggable divider
- **Distraction-free mode** — hides all chrome, just your text (`Ctrl/Cmd+Shift+D` or the toolbar button)
- **Direct file save-in-place** via the File System Access API — edits write straight back to the
  original file on disk (falls back to a plain download if the API isn't available in a given context)
- **Autosave** every few seconds (interval configurable in Settings)
- **Recent files** list that remembers real file handles, so reopening writes back to the same file
- **In-document search** (`Ctrl/Cmd+F`) plus a separate rendered-preview text search
- **Collapsible headers** — click the ▾ next to any heading in the preview to collapse that section;
  the editor gutter also supports code folding
- **Table generator** — pick rows/columns/header, see a live preview, get clean Markdown inserted
- **Drag & drop images** straight into the editor (embedded as data URIs, no separate asset folder)
- **Slash commands** — type `/` then `table`, `code`, `image`, `link`, `task`, `quote`, `hr`, `math`,
  or `toc`
- **Built-in cheat sheet** (`Ctrl/Cmd+Shift+K`) covering syntax, tables, math, slash commands, and
  keyboard shortcuts
- **KaTeX math rendering** — `$inline$` and `$$block$$`
- **Read-only preview** for `.pdf` (via Chrome's built-in viewer) and `.docx` (via a bundled renderer)
- Word/character count and cursor position in the status bar
- Unsaved-changes indicator, with a confirmation prompt before closing/navigating away

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl/Cmd+B` | Bold |
| `Ctrl/Cmd+I` | Italic |
| `Ctrl/Cmd+K` | Insert link |
| `Ctrl/Cmd+S` | Save |
| `Ctrl/Cmd+Shift+S` | Save As |
| `Ctrl/Cmd+F` | Find |
| `Ctrl/Cmd+O` | Open file |
| `Ctrl/Cmd+N` | New file |
| `Ctrl/Cmd+Z` / `Ctrl/Cmd+Shift+Z` | Undo / redo (works even when focus is in the preview pane) |
| `Ctrl/Cmd+\` | Cycle split → editor → preview |
| `Ctrl/Cmd+Shift+D` | Distraction-free mode |
| `Ctrl/Cmd+Shift+K` | Cheat sheet |
| `Esc` | Exit distraction-free mode / close dialogs |
| `Ctrl/Cmd+Shift+M` *(global)* | New blank document, from any tab |
| `Ctrl/Cmd+Shift+Y` *(global)* | Toggle distraction-free mode, from any tab |

> Chrome's global extension shortcuts only accept `Ctrl+Shift+…` or `Alt+Shift+…` combinations, so the
> two global commands above are separate from the in-editor shortcuts, which work once you're focused
> in the editor and aren't restricted the same way. Remap either at `chrome://extensions/shortcuts`.

## Installation

This is currently a developer/unpacked-load extension (not published to the Chrome Web Store).

1. Clone or download this repository.
2. Go to `chrome://extensions`.
3. Enable **Developer mode** (top right).
4. Click **Load unpacked** and select the project folder.
5. To edit local files on disk (`file:///path/to/note.md`), open the extension's **Details** page and
   enable **"Allow access to file URLs."** This is a Chrome-side setting the extension can't enable on
   its own.

### Opening files from your OS file browser

Double-clicking a `.md` file in File Explorer / Finder opens it in whatever app your OS has associated
with that extension — Chrome only if you've set it as the default handler for `.md` files. That's an
OS-level setting, not something the extension controls. Once a `.md` file is open in a Chrome tab
(via that association, by dragging the file into an open Chrome window, or via `Ctrl/Cmd+O` inside
Chrome), Markdown Studio activates automatically.

## Project structure

```
manifest.json          MV3 manifest
background.js          global commands + install defaults
popup/                  toolbar popup (new / open / recent / cheat sheet / settings)
options/                settings page (autosave interval, theme, default view)
content/                activates the editor on raw .md page loads
app/
  editor-core.js/.css   the editor engine — shared by the content script and the app tab
  app.html/.js          standalone app tab, plus read-only PDF/DOCX preview handling
  content-boot.js       boots the editor when injected by the content script
lib/                    bundled CodeMirror 5, marked.js, KaTeX, JSZip, docx-preview
icons/                  extension icon artwork
```

## How it works

- **Editor engine.** `app/editor-core.js` defines a single `MarkdownStudio` class that owns the whole
  UI — toolbar, CodeMirror instance, live preview, dialogs, autosave, and file I/O. It's mounted the
  same way in both contexts:
  - the standalone app tab (`app/app.html` → `app/app.js`), and
  - pages the content script takes over (`content/content.js` → `app/content-boot.js`).
- **Content script boundary.** Content scripts run in an *isolated JS world*: they share the page's
  DOM but have a separate global object from the page's own `window`. Because the editor's library
  scripts are injected as `<script src>` tags, they execute in the page's *main* world — so
  cross-context communication (init data in, boot success/failure out) goes through the DOM: a
  `data-mds-init` attribute for input, and `CustomEvent`s for status, rather than shared JS globals.
- **CSP compatibility.** Chrome applies a strict Content-Security-Policy to its own raw-text file
  viewer, which blocks inline `<script>` execution. Every script the extension injects into a page is
  loaded via `src=` (never inline), and cross-world messaging uses DOM events instead of
  `eval`-adjacent tricks.

## Rendering / editing stack

| Library | Used for | License |
|---|---|---|
| [CodeMirror 5](https://codemirror.net/5/) | Source editor, syntax highlighting, code folding, search | MIT |
| [marked](https://github.com/markedjs/marked) | Markdown → HTML rendering | MIT |
| [KaTeX](https://katex.org/) | Math rendering (`$...$`, `$$...$$`) | MIT |
| [docx-preview](https://github.com/VolodymyrBaydalka/docxjs) | Read-only `.docx` rendering | Apache-2.0 |
| [JSZip](https://stuk.github.io/jszip/) | `.docx` container parsing (dependency of docx-preview) | MIT / GPLv3 (dual) |

All libraries are bundled locally under `lib/` — nothing is fetched from a CDN at runtime.

## Known limitations

- `.pdf` and `.docx` are read-only previews, not editable in place.
- Recent-file entries rely on the File System Access API's file handles, which aren't transferable
  across browser restarts in all cases — if a handle goes stale, reopening from Recent will prompt you
  to pick the file again.
- Not yet published to the Chrome Web Store; installation is via "Load unpacked."

## Contributing

Issues and pull requests are welcome. If you're adding a feature that touches the content-script
injection path, keep the isolated-world/main-world boundary in mind (see "How it works" above) —
it's the source of most of the subtle bugs in this project's history.

## License

MIT — see [`LICENSE`](LICENSE). Bundled third-party libraries retain their own licenses (see the table
above).
