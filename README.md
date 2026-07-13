# Academic Research Gantt

> A single-file HTML template that renders publication-quality **16:9** and **2.45:1** Gantt charts for academic research proposals, opening reports, mid-term reviews, and final defenses. **WYSIWYG → Print-to-PDF → Drop into PPT.** Zero dependencies, zero build, zero CDN.

Licensed under [CC BY-NC 4.0](./LICENSE) — free for personal use with attribution, **commercial use prohibited**.

---

## Preview

| Standard 16:9 (13.33 × 7.5 in) | Wide 2.45:1 (18.38 × 7.5 in) |
|:---:|:---:|
| ![standard](./screenshots/standard.png) | ![wide](./screenshots/wide.png) |
| Use when the Gantt chart fills the entire PPT slide | Use when PPT has surrounding titles, footers, or annotations |

> Both previews are actual renderings of `gantt.html` with its default placeholder data, captured via Chrome headless → PDF → PNG. What you see is exactly what you'll get in your browser.

---

## Why this exists

Most academic-template Gantt charts force you to choose between:

1. **Heavyweight tools** — MS Project, Smartsheet, Tom's Planner — require accounts, exports, manual adjustments, and you still end up with a screenshot that looks like Excel.
2. **CSS-framework generators** — pull in 200 KB of Tailwind or D3, ship a build step, and produce a chart that doesn't match your institution's brand colors.
3. **Hand-crafted SVG** — beautiful, but every change is a code change.

This template is option **(4)** — a single HTML file with ~150 lines of layout CSS, a few lines of Frappe-inspired SVG arrow routing, and one editable data block at the top. Open the file, edit five variables, hit Ctrl/Cmd+P, drag the PDF into PPT.

---

## Features

- **Zero dependencies** — one self-contained `gantt.html`. No npm, no CDN, no fonts to download.
- **Two layouts in one file** — Standard 16:9 (PPT-fills-slide) and Wide 2.45:1 (PPT-with-surrounding-content). Toggle via the top-right button or URL hash (`#standard` / `#wide`).
- **Print-to-PDF ready** — the screen-only switcher hides automatically via `@media print`; output is a single-page PDF sized to your chosen aspect ratio.
- **Frappe-style smart dependency arrows** — three routing cases (same-row straight, cross-row L-route, tight-fit U-route) chosen automatically so arrows never collide with other bars.
- **Year-1 through Year-4 hierarchy** — one header band per year, exactly 4 tasks per year (optimal: 12–20 tasks total).
- **Cross-year tasks supported** — a Year-1 task can finish in Year-2's first quarter without breaking the chart.
- **Bilingual typography** — serif body (system Songti stack) + Times New Roman for numerals and English titles. Renders consistently on macOS, Windows, and Linux.
- **Print fidelity preserved** — decorative shadows, blurs, and animations are loaded only for screen. The PDF you produce is byte-identical regardless of whether you've viewed the page interactively.

---

## Quick start

### 1. Open in browser

```bash
# macOS
open gantt.html

# Linux
xdg-open gantt.html

# Windows
start gantt.html
```

A small mode-switcher panel appears in the top-right corner. The page will render with placeholder data.

### 2. Edit your project

Open `gantt.html` and **only edit the top section** labeled `1) INSTANCE DATA · EDIT THIS SECTION`:

| Variable | Description |
|----------|-------------|
| `START` | Project start date — `new Date(year, month-1, day)` |
| `TOTAL_DAYS` | Project duration in days (36 months → 1095; 48 months → 1461; 60 months → 1826) |
| `PROJECT.title` / `subtitle` / `period` / `months` | Header text, footer subtitle, research period label, month count |
| `DATA` | Task list — one object per year, four tasks each |
| `DEPS` | Dependencies — `[[fromId, toId], ...]` |

> ⚠️ The render logic lives in sections `2)–5)`. **Do not edit those** unless you want to change the layout, arrow algorithm, or design tokens.

### 3. Export to PDF

**Method A — Browser menu**

1. Click the mode-switcher button for your chosen layout.
2. Press `Ctrl/Cmd + P` → "Save as PDF".
3. Set **Margins** to **None** (critical).
4. Uncheck **Headers and footers** (critical).
5. Save, then drag the PDF into PowerPoint.

**Method B — Command line (batch / scripted)**

```bash
# Standard 16:9
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --no-sandbox --no-pdf-header-footer \
  --print-to-pdf=output_standard.pdf \
  file://"$(pwd)/gantt.html#standard"

# Wide 2.45:1
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --no-sandbox --no-pdf-header-footer \
  --print-to-pdf=output_wide.pdf \
  file://"$(pwd)/gantt.html#wide"
```

---

## Data format reference

### `DATA` — each entry

```js
{ yr:1, summary:"Foundation, prototyping, baseline.", color:"y1", tasks:[
  {id:"1.1", name:"Task 1.1 name", s:"YYYY-MM-DD", e:"YYYY-MM-DD"},
  {id:"1.2", name:"Task 1.2 name", s:"YYYY-MM-DD", e:"YYYY-MM-DD"},
  // ...
]}
```

| Field | Required | Description |
|-------|----------|-------------|
| `yr` | yes | 1–4 |
| `summary` | yes | Annual headline (8–16 characters renders best) |
| `color` | yes | `y1` (blue) / `y2` (green) / `y3` (orange) / `y4` (purple) |
| `tasks[].id` | yes | Used by `DEPS` to reference this task |
| `tasks[].name` | yes | Will be truncated if wider than the left column (~3.55 in) |
| `tasks[].s` / `e` | yes | ISO dates; cross-year allowed |

### `DEPS` — each entry

```js
["1.1","1.2"]   // 1.1 finishes → 1.2 starts
```

`from` must come before `to` in time. Referenced `id`s must exist in `DATA`.

### Color palette

| Year | Color | Hex |
|------|-------|-----|
| Y1 | Blue | `#2e6f9e` |
| Y2 | Green | `#2e7d4f` |
| Y3 | Orange | `#b85a1e` |
| Y4 | Purple | `#6e3f8a` |

To rebrand, edit the `:root { --y1: ...; --y2: ...; --y3: ...; --y4: ...; }` block at the top of the `<style>` section. All bars, year-tags, and year-bands inherit automatically.

---

## Dependency arrow algorithm

Inspired by [Frappe Gantt](https://github.com/frappe/gantt), each dependency pair `(from, to)` is routed as one of three cases:

| Condition | Route |
|-----------|-------|
| Same row | Horizontal straight line |
| Different rows, `to` starts far right of `from` (> 8px) | L-route (right → down → right with curve) |
| Different rows, `to` starts close to `from`'s end (≤ 8px) | Bounded U-route (12px left detour) |

Adjust the routing by editing three constants near the top of the `render()` function:

```js
const PADDING = 8;   // Same-row tolerance, in pixels
const CURVE   = 5;   // Corner-curve radius, in pixels
const DETOUR  = 12;  // U-route leftward distance, in pixels
```

The U-route is **bounded by the source bar's left edge** so its leftward sweep never crosses through any other bar.

---

## Architecture

The HTML file is structured into five clearly delimited sections, separated by `════` comments:

| Section | Lines | Purpose | Edit? |
|---------|-------|---------|-------|
| `1) INSTANCE DATA · EDIT THIS SECTION` | ~50 | `START`, `PROJECT`, `DATA`, `DEPS` — **your only edit zone** | ✅ Yes |
| `2) HEADER / FOOTER` | ~10 | Pushes `PROJECT` into the DOM | ❌ No |
| `3) RENDER` | ~20 | Builds the left-column task list | ❌ No |
| `4) BARS + ARROWS` | ~110 | SVG arrow routing + bar geometry | ❌ No |
| `5) MODE SWITCHER` | ~25 | Standard-vs-wide toggle + URL hash handler | ❌ No |

The CSS at the top of the file uses CSS custom properties for the entire palette, so rebranding is a one-line change.

---

## Project structure

```
academic-gantt/
├── LICENSE                  # CC BY-NC 4.0 — full text
├── README.md                # This file (English)
├── README.zh-CN.md          # Chinese version (中文文档)
├── .gitignore               # OS / IDE / PDF-output junk
├── gantt.html               # The single source file (template + instance)
└── screenshots/
    ├── standard.png         # 16:9 preview (actual render)
    └── wide.png             # 2.45:1 preview (actual render)
```

---

## Local development

There is no build step. To iterate:

1. Edit `gantt.html`.
2. Reload in browser (Cmd/Ctrl+R).
3. Switch modes / preview.

For a verification loop that catches layout breakage, run:

```bash
# Renders both modes to PDF and PNG (no manual clicking)
./scripts/render-previews.sh  # See "Optional helpers" below
```

---

## Optional helpers

A small helper script (`scripts/render-previews.sh`) regenerates both PNG previews from `gantt.html`. To add it:

```bash
mkdir -p scripts
cat > scripts/render-previews.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
for mode in standard wide; do
  "$CHROME" --headless --disable-gpu --no-sandbox --no-pdf-header-footer \
    --print-to-pdf=screenshots/_tmp.pdf "file://$(pwd)/gantt.html#$mode"
  sips -s format png screenshots/_tmp.pdf --out "screenshots/$mode.png" > /dev/null
  rm screenshots/_tmp.pdf
done
echo "Rendered screenshots/standard.png and screenshots/wide.png"
EOF
chmod +x scripts/render-previews.sh
```

(On Linux / Windows substitute the Chrome binary path and use `pdftoppm -png` or `gswin64c` instead of `sips`.)

---

## Roadmap

- [ ] Auto-derive 12 quarter labels from `START` + `TOTAL_DAYS`
- [ ] Dependency edge types (FS / SS / FF / SF) in `DEPS`
- [ ] SVG export that doesn't depend on Chrome headless
- [ ] Excel → JSON conversion script (`gen_gantt.py`)

---

## License

This project is licensed under [CC BY-NC 4.0](./LICENSE).

- ✅ Personal use, modification, redistribution
- ✅ Attribution required (link back to this repo)
- ❌ **Commercial use prohibited** — contact the author for a separate license

---

## Acknowledgments

- Smart dependency arrow routing: [Frappe Gantt](https://github.com/frappe/gantt)
- Color palette principles: [Datawrapper](https://www.datawrapper.de/) color guidance for charts
- Typography: system Songti stack (macOS, iOS, Windows Microsoft YaHei, Linux Noto CJK)
