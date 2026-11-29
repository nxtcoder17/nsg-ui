# nsg-ui-md

Reading typography for rendered markdown, built on the **nsg-ui** foundations.

This is an extension, not a foundation. It ships no palette, paints no page and
declares no components — it styles the inside of one element. The page is already
painted by an nsg-ui theme, and every value here is a `var()` into that theme.

```css
@import 'tailwindcss';
@import 'nsg-ui/themes/modern-brut.css';
@import 'nsg-ui-md/prose.css';            /* after the theme */
```

```html
<div class="nsg-prose">…rendered markdown…</div>
```

No build step, no JavaScript, no peer runtime: one plain CSS file.

## Order matters

The file is a layer on the theme, not a replacement for it. Import it after the
theme, and put `nsg-prose` inside an element that already resolves the
foundation's tokens (normally `<html data-nsg-theme="…">`).

A missing theme does not throw — every `var()` is simply invalid at computed-value
time, so text inherits and the prose reads as unstyled. If your markdown looks
default, check the theme import and its order before anything else.

## Tokens

nsg-ui owns colour, type and geometry. These four are the reading scale, and the
only knobs most consumers set. Put them on `:root` or any ancestor — the file
reads them with defaults, so overriding one never fights a declaration:

| token | controls | default |
| --- | --- | --- |
| `--prose-font` | reading face | `--font-sans` |
| `--prose-size` | body size | `1.185rem` |
| `--prose-leading` | body line-height | `1.72` |
| `--prose-scroll-margin` | heading anchor offset | `5rem` |

A serif reading face is a one-liner, and stays your choice rather than the
library's:

```css
:root {
  --prose-font: 'Newsreader', Georgia, serif;
}
```

## Markup contract

The stylesheet styles markdown's own elements (`p`, `h2`, `ul`, `table`, `pre`,
`blockquote`, `dl`, `details`, `kbd`, `mark`, `footnotes`…) with no classes. The
renderer adds only the hooks below; everything is scoped under `.nsg-prose`, so
none of it can leak into application UI.

| hook | shape | owned by |
| --- | --- | --- |
| callout | `.callout[data-kind="note \| tip \| warn \| danger \| important"] > .callout-title` | renderer |
| code block | `.code-wrap > button.code-copy[data-label] + pre` | renderer |
| wide table | `.table-shell > .table-wrap > table`, plus `.table-fade` and `.table-hint` | renderer; app toggles `[hidden]` on both while the table overflows |
| diagram | `figure.diagram[data-diagram] > .diagram-canvas`, `.diagram-src`, `.diagram-note` | renderer; app draws the SVG and un-hides `.diagram-note` on failure |
| section number | `h2 > .h-num[aria-hidden="true"]` | renderer |
| deck | `h2.deck` | renderer |
| heading permalink | `a.header-anchor[href="#id"][data-label]` | renderer; app copies the URL |
| task list | `.contains-task-list > li.task-list-item > input[type=checkbox]` | markdown-it-task-lists |

States are data, not classes: `data-kind` for callouts, `data-label` for chips and
permalinks, the native `hidden` attribute for fades and notes. That keeps the
stylesheet from growing a class per state.

Deliberately **not** included: highlighting, diagram rendering, clipboard
behaviour, scroll detection, embed facades, sanitising. Those are application
concerns; this file only decides how their output looks.

## Plain HTML

No Tailwind needed. Link the compiled foundation, then this file:

```html
<link rel="stylesheet" href="https://nsg-ui.pages.dev/assets/modern-brut.min.css" />
<link rel="stylesheet" href="https://unpkg.com/nsg-ui-md/prose.css" />
```

## What it does not do

- It does not restyle components. `.nsg-prose` never touches `.nsg-button` and
  friends; markdown is not UI.
- It does not set a page background, a measure, or a column. The document column
  belongs to the application.
- It does not choose a reading face. `--font-sans` is the default because a
  foundation should not smuggle a webfont into every consumer.
