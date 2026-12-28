# social-card

Renders a 1280×640 social preview PNG for a repository from a TOML content file
and an HTML layout. The content says what the repository is; the layout decides how
it looks, so one content file can be rendered through any layout.

## Setup

Needs [uv](https://docs.astral.sh/uv/). `card.py` declares its own dependencies
(Jinja for templates, Playwright to screenshot them), so there is no venv to make.
Once per machine, fetch the browser and, on Linux, its system libraries:

```bash
uv run --with playwright playwright install chromium
uv run --with playwright playwright install-deps chromium  # Linux; uses sudo
```

## Usage

```bash
uv run tools/social-card/card.py tools/social-card/cards/scaffold.toml
# -> tools/social-card/out/scaffold.png; -o picks another path

# Try the same content in another layout, without editing the file:
uv run tools/social-card/card.py tools/social-card/cards/memcp.toml -l constellation
# -> tools/social-card/out/memcp-constellation.png
```

Upload the PNG in the repository's **Settings → General → Social preview**.

## Content

All fields are optional except `name`; a layout uses the ones it supports and ignores
the rest. `cards/` has worked examples.

| Field | Type | Meaning |
|-------|------|---------|
| `size` | `[width, height]` | Canvas size in pixels. Default `[1280, 640]`, the social preview size |
| `layout` | string | A layout in `layouts/` by name, or a path to an `.html` file relative to the content file. Default `showcase` |
| `owner` | string | Account or organization |
| `name` | string | Repository name |
| `headline` | string | One-line pitch |
| `description` | string | Longer text; `\n` forces a line break |
| `chips` | list of strings | Short feature labels |
| `footer` | list of `{ text, style }` | Text segments in a row; `style` is a class the layout defines |
| `icon` | path | SVG or PNG, relative to the content file. Any `icon` key in a nested table is resolved the same way |
| `name_accent` | string | Part of `name` to highlight, in layouts that support it |
| `chips_title` | string | Heading over the chips, in layouts that show one |
| `show_chips` | boolean | In the split layouts, also list `chips` under the description |
| `[style]` | table | Overrides for the layout's CSS custom properties, without the `--`: `tile-from = "#1a7f37"` sets `--tile-from` |

## Layouts

### showcase

Owner and name, an icon tile on the right, headline and description, up to two rows
of three chips, and a code-styled footer, on GitHub's dark palette. The tile appears
only when there is an `icon`.

Footer styles: `muted` (default), `fg`, `string`, `success`.

`[style]` keys: `tile-from`, `tile-to`, `tile-size`, `icon-size`, `chip-font`
(`"Noto Sans"` or `'"DejaVu Sans Mono"'`), and the palette: `bg-top`, `bg-bottom`,
`fg`, `muted`, `string`, `success`, `chip-fill`, `chip-line`, `chip-dot`.

### tome

An open spellbook on leather: owner, name with its first letter (or `name_accent`)
in red, headline, description, an optional `epigraph` quotation with its
`epigraph_source`, and footer on the left page; the chips as numbered chapters on
the right, under `chips_title` (default "Spells within"). The icon is drawn as a gold seal behind the
right page's lower corner; it is used as a mask, so any single-colour SVG or PNG works.

Footer styles: `muted` (default), `fg`, `string`, `success`.

`[style]` keys: `leather`, `leather-edge`, `cover`, `parchment`, `parchment-edge`,
`page-stack`, `ink`, `ink-faded`, `rubric`, `gold`, `sigil-size`.

### recall, recall-constellation, constellation, index-cards, devices, matrix, chart, terminal, gauge, gem-grid, gem-log, gem-ladder, trade-themes, quote-board, notifications, pipeline, repo-tree, hero, before-after, streak, rune-circle, catalogue, combine, order-ticket

Twenty-four layouts that share a dark text column on the left: owner, name with
`name_accent` in a gradient, headline, description and footer. Each draws something
different on the right.

- **recall** shows a conversation in which an assistant uses a tool, for a project
  whose value is what happens across sessions:

  ```toml
  [[sessions]]
  label = "Mon · session 1"
  turns = [
    { user = "We deploy with uv, never pip." },
    { tool = "add_memory", result = "✓ stored", style = "success" },
  ]
  ```

  A turn is `user`, `ai` or `tool` (with an optional `result` and its `style`).
  `user` and `ai` take a string or footer-style segments, where `style = "code"` sets
  monospace.
- **recall-constellation** is recall with a faint constellation drawn inside the chat
  panel.
- **constellation** draws `nodes` (or, without them, `chips`) as labelled points
  linked to a hub that holds the icon, over a starfield.
- **index-cards** fans up to three `cards`, each `{ label, text }`, as ruled cards.
- **devices** shows up to three `devices` (`{ name, icon }`) as windows, each listing
  `tree_root` and the `tree` items with a check, linked through a hub that holds the
  icon.
- **matrix** sets the same `tree` against up to four `devices`, a check in every
  cell.
- **chart** plots one series from a `[chart]` table: `points` as `[x, y]` pairs,
  `x_ticks`, `y_ticks`, `y_max`, `y_suffix`, `x_label`, `y_label` and `log_x`. An
  optional `zone = { from, label }` shades everything past `from` in the critical
  colour, and `marker = { at, label, value }` draws a dashed line with its value.
- **terminal** shows a `[run]`: a `command`, `steps` (`{ name, result, failed }`) and
  an outcome box (`outcome_label`, `outcome` and `outcome_detail`, each a string or
  footer-style segments).
- **gauge** draws a `[gauge]` dial from `min` (default 0) to `max`, with `tick_step`,
  a needle at `value` (shown as `value_text` if given), a `caption`, and `bands`, each
  `{ to, style, label }` with `style` one of `good`, `warning`, `critical`.
- **gem-grid**, **gem-log** and **gem-ladder** draw King of Thieves-style gems, each a
  code such as `y8` (colour `r`, `b`, `y`, `g` or `p`, then tier 1-8). `gem_target` is
  written in kot-skipper's own `--gems` syntax (`"7 8 r6"`: tiers, colours, or a colour
  and tier), and decides what each layout lights. gem-grid shows every gem with the
  targeted ones lit and a caption naming them; gem-log reads `bases`, a list of gem
  lists, and skips bases until one holds a targeted gem; gem-ladder climbs tiers 1-8
  of `ladder_colour` (default `p`).
- **trade-themes** draws one `trade` in up to three `themes`, fanned with the last in
  front. A trade is `{ status, partner, give, receive }`, each side `{ total, items }`
  with up to four `{ icon, value }` items; a theme is `{ label, card, box, edge, ink,
  muted, value }`, its colours as CSS values.
- **quote-board** draws a `[quote_board]`: a `title` beside a live dot, then up to five
  `rows`, each `{ symbol, market, price, move }`, where `move` is `up` or `down` and
  colours the price. This layout is set larger than the others throughout, and draws
  `chips` as a checked list rather than pills, so that it still reads where a link
  preview shows the card about 500px wide; it holds few rows for the same reason.
- **notifications** stacks up to three phone-style alerts, each `{ icon, app, time,
  title, body }`.
- **pipeline** draws `pipelines`, each `{ label, steps }` with steps `{ title, detail }`:
  the first two as columns of checked steps, the first step of each as its trigger, and
  a third as a strip of chips along the bottom.
- **repo-tree** lists `tree_root` and up to nine `tree` items, each a path string or
  `{ path, note, mark }`; `mark = true` highlights a row. Plain strings render too, so
  a devices or matrix content file also works here.
- **hero** sets one big glowing icon among sparkles: `hero.icon`, or the card's `icon`.
  A `checklist = { title, items }` of up to five lines replaces the description.
  `[style]` adds `hero-ink`, `hero-glow`, `hero-glow-far` and `sparkle`.
- **before-after** sets a list of chores against the same list solved:
  `before_after = { title, before = { label, items }, after = { label, items } }`, up to
  five items a side.
- **streak** shows `streak = { rows }`, each `{ label, status }`, the last of up to six
  highlighted.
- **rune-circle** sets up to nine `runes` (or, without them, `chips`) around a magic
  circle with `hero.icon` (or the card's icon) at its centre. `[style]` adds `rune`,
  `ring` and `star`.
- **catalogue** tiles up to eight `catalogue` entries, each `{ name, icon, note }`, in
  two columns.
- **combine** shows `combine = { input, modifier, result, tags }`: three `{ icon, label }`
  slots joined by + and =, with `tags` beneath.
- **order-ticket** writes a brokerage confirmation slip, for a project judged by the
  order it sends and by what it does before sending one. A `[ticket]` holds a `title`
  and an optional `badge` beside it, its `lines`, and a `stamp` struck at an angle
  across the foot:

  ```toml
  [ticket]
  title = "Order ticket"
  lines = [{ label = "Symbol", value = "AAPL" }, { label = "Action", value = "BUY" }]
  stamp = "Dry run"
  stamp_detail = "no order sent"
  stamp_style = "warning"
  ```

  A line's `style`, `warning` or `critical`, colours its value; a value too long for its
  column shrinks, and stops the render rather than being cut off. The slip holds six
  lines, and a seventh stops the render too, rather than going quietly missing from the
  card. `stamp_detail` is a
  string or footer-style segments. `stamp_style` and `badge_style` name a palette colour
  (`success`, `warning`, `critical`, `accent-from`, `accent-to`, `fg`, `muted`) and
  default to `success` and `warning`; the card's `icon` sits in the slip's header, and
  the accent gradient runs down its binding edge. It adds no `[style]` keys of its own.

The two constellation layouts scatter their stars from a fixed `seed` (a whole
number), so a render is repeatable; set it in the content file to try another
pattern.

Footer styles: `muted` (default), `fg`, `accent-text`, `success`.

`[style]` keys: `bg`, `glow`, `fg`, `muted`, `line`, `accent-from`, `accent-to`,
`success`; constellation adds `hub-size`, `link`, `node-glow`; recall-constellation
adds `link`, `node-glow`, `panel-fill`; devices adds `window`, `link-color`; all share `warning` and `critical` for status; index-cards adds
`card-paper`, `card-rule`, `card-ink`, `card-label`.

### now-building

A small "currently building" plate in Merlin's Atlas dark theme, for a profile README
rather than a repository: drawn at 640×390 (set `size = [640, 390]`) to be shown at
half size. Fields: `overline`, `name`, `pitch`, `tags` and `facts` (joined with
` · `). `[style]` keys: `background`, `plate`, `ink`, `muted`, `ember`, `hairline`,
`radius`.

### Writing a layout

A layout is a [Jinja](https://jinja.palletsprojects.com/) template rendered at
1280×640. Besides the content fields it receives:

- `style_vars`: put it in `<html style="{{ style_vars }}">` so `[style]` overrides
  the defaults the layout declares on `:root`.
- `fonts`: URL of `fonts/`, for `@font-face`.
- `icon`: already a URL.

If the layout needs work after the fonts load, such as fitting text, assign a promise
to `window.cardReady`; the screenshot waits for it.

Bundled layouts stay on the template search path, so a layout kept anywhere can
`{% extends "_split.html" %}` (or any bundled layout) and override its `style`, `art`
and `script` blocks. `_macros.html` holds pieces shared between layouts: `check()`;
`glyph()`, which draws a single-colour icon in the surrounding text colour; and
`segments()`, which renders a string or a list of `{ text, style }`. `_gems.js` draws
the gems; the gem layouts pull it into their script with a Jinja include. In the split
layouts' scripts, `esc()` escapes text written into markup.

If a `.fit` line still overflows at the smallest size, `card.py` stops with an error
naming the text rather than writing a card with it cut off.

A layout refuses content it cannot draw by reading a name that says what is wrong, such
as `{{ order_ticket_draws_at_most_six_lines.stop }}` inside the test that caught it:
`card.py` reports the undefined name against the layout and writes no card. Silently
dropping what does not fit would leave a card that looks finished and is not.

## Fonts

`fonts/` bundles Noto Sans ([OFL](fonts/NotoSans-OFL.txt)), Cinzel
([OFL](fonts/Cinzel-OFL.txt)), EB Garamond and EB Garamond Italic ([OFL](fonts/EBGaramond-OFL.txt)),
Rubik ([OFL](fonts/Rubik-OFL.txt)) and DejaVu Sans Mono ([licence](fonts/DejaVu-LICENSE.txt))
so cards render the same on every machine. The base layouts declare every one of these but
Cinzel, EB Garamond upright and Rubik; a layout that wants one declares it in its own
`style` block, as quote-board does for Rubik.
