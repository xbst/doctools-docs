# Themes

A theme sets the colors, fonts and controls of a generated pinout. In **classic view** you choose a connector to see its pinout in a tooltip or panel. In **diagram view** you see every pinout around the board at once. Both views use the same connector boxes, drawings, pin colors and labels.

Themes are bundled with `pinconnect` the same way connector types are, and you can add your own.

## Applying a theme

Set the board's theme in the `[board]` table of your [board config](board-toml.md):

```toml
[board]
title = "My Board"
image = "board.png"
width = 1920
height = 1080
theme = "atlas"
```

In the [designer](../designer.md#7-generate-the-pinout), select **Atlas** in the **Theme** menu and press **Generate HTML**. To override the board's theme for one HTML render, use the [command line](../command-line.md#choose-a-theme).

```bash
pinconnect board.toml --theme atlas -i
```

Precedence is **`--theme` → `[board] theme` → `default`**. A theme name is resolved from the board's `theme_dir` (default `./themes`, next to the config) first, then from the themes bundled with the package. An unknown name is an error naming both places it looked.

## Bundled themes

| Theme | Look |
|-------|------|
| `default` | The stock light/dark palette with Roboto. What you get with no theme. |
| `atlas` | Opens with all connectors in a diagram. Includes a view switch, zoom and pan in both views, and PNG export. Barlow Semi Condensed for text and IBM Plex Mono for pin labels. |
| `slate` | Cool blue-gray, Glegoo — a serif face. |
| `ocean` | Teal and cyan, Lexend. Roomy: larger list text and symbols, and the list always sits below the board. |
| `terminal` | Green and pixel-monospaced (Geist Pixel), connector list open by default, symbols off. |
| `midnight` | Indigo/violet, Inter UI with a monospaced pin-label font. Stacks below 720px. |
| `workbench` | Warm neutrals with an amber accent, Inter. The pinout shows in a permanent panel under the board instead of a tooltip; list open, stacks below 900px. |

Atlas is the only bundled theme that opens in diagram view. The other six use classic view. Every theme has a [light and dark palette](#light-and-dark-mode).

## Reading a diagram

[Try the jumper board in Atlas](../examples/jumpers.md#all-six-pinouts-in-atlas). Each card shows the connector name, any enabled symbol, the oriented drawing with its pin labels, the type and count where applicable, and the full description. A [`none` connector](connector-types.md) gets a text card. Jumper choices and their descriptions appear directly on the card.

A single connector has a line to its card. PinConnect looks for nearby, regularly spaced connectors with matching type, orientation and pin count, including pins supplied by the type. One box surrounds the group on the photo. A short line connects that box to an outlined grid of cards. Rows and columns follow the photo, including any empty slots. A gap or an irregular arrangement can split a group. You don't need to name a group, reorder the config or place the cards yourself.

For example, **Fan voltage**, **Microstepping (A4988)** and **Data routing** share one row on the jumper board. All three are six-pin headers. Each has its own pin labels and settings. Hover over a header or its card to highlight just that pair.

| To | Action |
| --- | --- |
| Read a card | Click or tap the connector or its card to keep the pair highlighted and bring a small card into reading range. Select it again, select the background or press **Escape** to clear the highlight. |
| Change a jumper | Hover over a choice to preview the caps. Click or tap the choice to set it. Each group starts on its default, or its first choice if there is no default. |
| Zoom and pan | Pinch, use **−** and **+**, or hold **Ctrl** or **Command** while scrolling. Drag to pan when zoomed in. **Fit** restores the overview. |
| Scroll past an embedded diagram | At **Fit**, swipe vertically with one finger to scroll the page. After zooming in, use **Fit** to return to page scrolling. |
| Use the keyboard | **Tab** to a hotspot or card to highlight the pair without zooming. Press **Enter** or **Space** to select it or activate a focused jumper choice. With the zoomed diagram itself focused, use the arrow keys to pan. Hold **Shift** for larger steps. |
| Change views | Use **Show classic view** or **Show diagram**. Each view remembers its own zoom and position. Your diagram choices survive the switch. Reopening a classic pinout starts it at its defaults. |

If the theme offers a view switch, you can link directly to either view by adding `?view=diagram` or `?view=classic` to the HTML file's URL.

## Save diagram as PNG

The [designer's **Export PNG** button](../designer.md#export-a-png-diagram) works with all seven bundled themes. You can pick a theme for the image without changing the board's theme or adding any controls to the HTML.

In a generated page with PNG export enabled, use **Save diagram as PNG** in either view. Look for the download icon on narrow screens. The PNG includes the title, photo, every card with its labels, symbols and descriptions, the group outlines and links, and all jumper choices and cap positions in the current light or dark colors. Zoom and pan have no effect on the saved area. The image leaves out the toolbar, classic list and tooltips, selection highlights, keyboard focus and hover previews.

The image uses the choices you made on the diagram. When you save from classic view with a connector pinned, the choices in that tooltip or panel apply to that connector in the PNG only. Unchanged groups use their starting positions.

A desktop browser usually downloads the file immediately. On a phone, choose **Download PNG** or **Open PNG**. If your browser supports it, touch and hold the opened image to save it. For large diagrams PinConnect may reduce the resolution to fit the device. The dialog shows the pixel dimensions and the whole diagram stays in the image.

!!! tip "If the browser cannot read the board photo"
    Opening an HTML file directly from disk can let you see a relative photo while blocking the browser from copying it into a PNG. Choose the original photo in the dialog to retry. The file stays in your browser for that attempt. To avoid the prompt when sharing the HTML, [embed the photo](../command-line.md#embed-the-board-image) with `pinconnect board.toml -i` or turn on **Embed image** in the [designer](../designer.md#7-generate-the-pinout).

## Light and dark mode

The generated pinout has no light/dark control of its own: it takes the scheme from its surroundings. In order, it follows a `?theme=dark` or `?theme=light` parameter, then the embedding page's scheme (same origin only, tracked live), then the reader's OS preference. A parent page on another origin sets it by posting `{ pinconnectTheme: "dark" }` to the iframe.

[Light and dark mode](../../guides/light-dark.md) explains each step and the message in full, and the [light and dark example](../examples/light-dark.md) shows it live.

## Theme gallery

The same board in all seven themes. The classic examples show the connector list with **Filament Sensors 1** pinned. Atlas highlights the same connector and its card in the full diagram.

### `atlas`

The light palette pairs an ice-blue background (`#eaf2f4`) with ink-blue text (`#102f45`) and teal outlines (`#007672`). The dark palette uses deep blue (`#0d1d2a`), pale text (`#e9f5f8`) and turquoise outlines (`#60e1cf`). See [`atlas.toml`](https://github.com/xbst/PinConnect/blob/master/src/pinconnect/themes/atlas.toml) for both palettes. Select either image to see it at full size.

| Light | Dark |
|:-----:|:----:|
| [![Light Atlas diagram with Filament Sensors 1 highlighted on the photo and in the bottom row of cards](../../assets/pinconnect/theme-atlas-light.webp)](../../assets/pinconnect/theme-atlas-light.webp) | [![Dark Atlas diagram with the first filament sensor and its card outlined in turquoise](../../assets/pinconnect/theme-atlas-dark.webp)](../../assets/pinconnect/theme-atlas-dark.webp) |

### `default`

| Light | Dark |
|:-----:|:----:|
| ![default theme, light mode](../../assets/pinconnect/theme-default-light.webp) | ![default theme, dark mode](../../assets/pinconnect/theme-default-dark.webp) |

### `slate`

| Light | Dark |
|:-----:|:----:|
| ![slate theme, light mode](../../assets/pinconnect/theme-slate-light.webp) | ![slate theme, dark mode](../../assets/pinconnect/theme-slate-dark.webp) |

### `ocean`

Ocean sets `sidebar_stack_breakpoint = 6000`, so the connector list is stacked **below** the board at any window width. These shots are full-page to show it.

| Light | Dark |
|:-----:|:----:|
| ![ocean theme, light mode](../../assets/pinconnect/theme-ocean-light.webp) | ![ocean theme, dark mode](../../assets/pinconnect/theme-ocean-dark.webp) |

### `terminal`

| Light | Dark |
|:-----:|:----:|
| ![terminal theme, light mode](../../assets/pinconnect/theme-terminal-light.webp) | ![terminal theme, dark mode](../../assets/pinconnect/theme-terminal-dark.webp) |

### `midnight`

| Light | Dark |
|:-----:|:----:|
| ![midnight theme, light mode](../../assets/pinconnect/theme-midnight-light.webp) | ![midnight theme, dark mode](../../assets/pinconnect/theme-midnight-dark.webp) |

### `workbench`

Warm neutrals with an amber accent and Inter. This one demonstrates `tooltip_placement = "panel"`: instead of a floating tooltip, each connector's pinout appears in a permanent box under the board, which shows the hint and credit until a connector is chosen. The list is open by default and stacks below 900px.

| Light | Dark |
|:-----:|:----:|
| ![workbench theme, light mode](../../assets/pinconnect/theme-workbench-light.webp) | ![workbench theme, dark mode](../../assets/pinconnect/theme-workbench-dark.webp) |

## Anatomy of a theme file

A theme is a TOML file whose name is the theme name (`midnight.toml` defines `midnight`). Every field is optional and **merges over the built-in defaults**, so a theme only states what differs. A minimal theme is just a name:

```toml
[theme]
name = "My Theme"
```

`name` is the display name — what the designer's Theme dropdown shows. It defaults to the file's own name, so it is only worth setting when you want something friendlier than the filename. Boards and `--theme` always refer to a theme by its **filename**, not this.

### `[colors.light]` / `[colors.dark]`

CSS color values (hex, `rgb()`, `rgba()`, …). Token names are the generated CSS variables without the leading `--`. `light` applies in light mode, `dark` in dark mode.

| Token | What it colors |
|-------|-----------------|
| `bg` | Page background |
| `text` | Primary text |
| `tip-bg` | Diagram card, jumper choice, tooltip and connector-list backgrounds |
| `tip-border` | Card, choice, tooltip and list borders |
| `tip-shadow` | Tooltip / list shadow |
| `hs-hover`, `hs-stroke`, `hs-active` | Hotspot hover fill, outline, and pinned fill |
| `hint-bg`, `hint-text` | Hint pill background / text |
| `divider` | Divider lines |
| `conn-body`, `conn-cavity`, `conn-stroke` | Connector housing fill, cavity fill, outlines |
| `line-color` | Pin lead lines, diagram links and card grid outlines |
| `label-color` | Pin label text (and connector symbols) |
| `desc-color` | Connector description text |
| `type-color` | Connector type / pin-count text |
| `scroll-thumb`, `scroll-track` | Themed scrollbar thumb and track |
| `jumper`, `jumper-stroke` | Jumper cap fill, and its outline and openings, on headers with [jumper settings](board-toml.md#connectorsetting) |

```toml
[colors.light]
bg          = "#f8fafc"
text        = "#0f172a"
hs-stroke   = "rgba(37,99,235,.55)"
conn-body   = "#e8edf3"

[colors.dark]
bg          = "#0b1220"
text        = "#e2e8f0"
```

Setting `bg = "transparent"` in both palettes lets an embedded pinout take the background of whatever it sits in — an admonition, a card, the page itself — instead of painting its own.
The generated page declares a `color-scheme` to match the palette it is showing, which is what browsers require before they will let an iframe stay transparent over a host page in the opposite mode.

Names outside this table are not rejected — they are emitted as CSS variables too. Defining `my-accent` in both palettes gives you `var(--my-accent)` to use from [`[extra_css]`](#extra_css), with light/dark switching handled for you.

Values are checked as they load. A bare hex with no `#` (`bg = "f8f8f8"`) is not valid CSS — the browser drops the declaration that uses it and paints the element transparent instead — so `pinconnect` adds the `#` for you and prints a warning. A value that is no recognizable color at all (a misspelled `gray`, say) is left alone but still warned about, since it would silently leave that element unstyled. Both are warnings, not errors: the page is still written. The designer shows the same warnings in its Generate dialog.

Only the tokens in the table above are checked this way. A name outside it may legitimately hold any CSS your `[extra_css]` wants, so only the missing-`#` repair applies there.

### `[font]` and `[font.label]`

The UI font, and optionally a separate font for the pin labels in the connector diagrams.

| Key | Meaning |
|-----|---------|
| `family` | Font family name |
| `source` | `google` (loaded from Google Fonts), `bundled` (a font file embedded in the output as base64, keeping it self-contained), or `system` (`family` is used verbatim as a CSS stack) |
| `weights` | Weights to request, e.g. `"400;500;600"` — `google` only |
| `file` | Path to the font file relative to the theme, e.g. `"inter.woff2"` — `bundled` only |

`[font.label]` takes the same keys and defaults to `[font]` when omitted.

```toml
[font]
family = "Inter"
source = "google"
weights = "400;500;600"

[font.label]
family = "JetBrains Mono"
source = "google"
weights = "400;500"
```

### `[behavior]`

| Key | Default | Effect |
|-----|---------|--------|
| `sidebar_default_open` | `false` | Start with the connector list shown |
| `sidebar_max_width` | `340` | Max list width in px; the panel sizes to its content up to this (and 40vw), wrapping only if longer |
| `sidebar_responsive_stack` | `false` | Below the breakpoint, the list moves **below** the board and animates open/closed |
| `sidebar_stack_breakpoint` | `640` | Width in px at/under which stacking kicks in |
| `show_symbols` | `true` | Show per-connector [symbols](board-toml.md#symbol); `false` hides them even if set on the board |
| `symbol_style_fallback` | `false` | Give symbol-less connectors a default icon based on their type's style, and pin headers with jumper settings the `setting` icon |
| `font_scale` | `1.0` | Scale the list / tooltip / bottom-bar text |
| `symbol_size` | `16` | Connector-symbol icon size in px |
| `tooltip_box_scale` | `1.5` | Tooltip drawing's long side, as a multiple of the connector's box on the board. `0` pins it to its natural size |
| `tooltip_min_scale` | `0.5` | Smallest fraction of natural size the drawing may shrink to |
| `hint_autohide` | `0` | Seconds before the "Click or tap a connector" hint fades out, leaving the PinConnect credit (to make it smaller); the first hover or tap on a connector hides it too. `0` keeps it |
| `hint_placement` | `"overlay"` | Where the hint pill sits: `"overlay"` floats it over the bottom edge of the board area to make the layout more compact, `"below"` puts it in flow under the board so it can never cover a connector |
| `tooltip_placement` | `"auto"` | `"float"` keeps the tooltip beside its connector, `"below"` always parks it under the board, `"auto"` parks it below on narrow screens when the board is short enough to leave room and floats otherwise, `"panel"` replaces the tooltip with a permanent box under the board |
| `tooltip_below_breakpoint` | `768` | Width in px at/under which `"auto"` may place tooltips below the board |
| `tooltip_max_width` | `420` | Tooltip box max width in px; always capped by the viewport width |
| `tooltip_panel_min_height` | `0` | Floor in px for the `"panel"` box; it is otherwise exactly as tall as the tallest connector's pinout, so it never scrolls |
| `fullscreen_button` | `true` | Show a fullscreen button in the toolbar |
| `default_view` | `"classic"` | Open in `"classic"` or `"diagram"` view |
| `view_switch_button` | `false` | Offer a button named for the destination view |
| `classic_pan_zoom` | `false` | Enable pan, zoom and Fit in classic view. Diagram view always has them. |
| `diagram_export_button` | `false` | Offer [Save diagram as PNG](#save-diagram-as-png) in either view, even on a classic page without a view switch |

The four view and export settings are independent. Omitting them keeps the classic defaults. List, hint and tooltip placement settings apply to classic view. Diagram view keeps its cards around the board even on a phone.

To open in diagram view with the same controls as Atlas, put this in your **theme file**.

```toml
[behavior]
default_view = "diagram"
view_switch_button = true
classic_pan_zoom = true
diagram_export_button = true
```

To open in classic view with a list that stacks below the board on small screens, then let readers switch to the diagram, use this version.

```toml
[behavior]
default_view             = "classic"
view_switch_button       = true
sidebar_default_open     = true
sidebar_responsive_stack = true
sidebar_stack_breakpoint = 720
font_scale               = 1.1
```

> **Tooltip sizing.** The connector drawing in a tooltip is sized from the connector's box on the board rather than a fixed pixel size, so it shrinks along with the board instead of covering it on a small screen. It tracks the board live — resizing the window or opening the list re-fits the open tooltip. Two bounds keep it sane: it never grows past the drawing's natural size (so wide screens look exactly as they did before), and never shrinks below `tooltip_min_scale` of it (so pin labels stay readable). Raise `tooltip_box_scale` for larger tooltips, or set it to `0` to opt out entirely.

> **Panel mode.** With `tooltip_placement = "panel"` there is no floating tooltip: a permanent box sits under the board, beside a full-height connector list on wide screens and between the board and the list when stacked. `hint_placement` has no effect in this mode, since the hint lives in the panel.

> **Fullscreen.** The fullscreen button gives the pinout the whole screen. If the browser or the embedding page disallows element fullscreen, PinConnect tries to open the pinout in a new tab. [md-iframe](../../md-iframe/embedding.md) allows fullscreen. The button disappears when neither option is available or when you set `fullscreen_button = false`.

> **Responsive stacking and embedding.** In a theme with responsive stacking, [md-iframe](../../md-iframe/embedding.md) adjusts the frame height to fit the stacked classic view. Switching to the diagram restores the original frame size. Switching back resumes [auto-height](../../md-iframe/auto-height.md).

### `[extra_css]`

A raw-CSS escape hatch appended after the generated variable blocks, for anything the tokens can't express. It is emitted verbatim, so it is a trusted, author-controlled surface — keep board data out of it.

```toml
[extra_css]
css = """
.bb { font-style: italic; }
"""
```

## Creating your own theme

1. Copy [`default.toml`](https://github.com/xbst/PinConnect/blob/master/src/pinconnect/themes/default.toml) (it documents every token) to `<name>.toml`, and uncomment/override what you want to change.
2. Put it either in the **bundled themes** folder (`src/pinconnect/themes/` in a clone of the repository, shipped with the package) or in a **board-local** `theme_dir` next to your board config (handy for a project- or site-specific theme you don't want to bundle). A board-local theme of the same name overrides a bundled one.
3. Reference it with `theme = "<name>"` (or `--theme <name>`).

A theme in the bundled folder appears in the designer's Theme selector when you reload the designer, with nothing to regenerate or restart: the designer reads the same files the generator does.

A board-local theme is a different matter. The designer has your config text but not your `theme_dir`, so it cannot load the theme, and it will render with the bundled theme of the same name or fall back to the default. It says so when that happens. Use the [command line](../command-line.md) for those boards, or bundle the theme.

## Tips

- Because tokens merge over the defaults, start from a couple of overrides (`bg`, `text`, an accent) and add more only as needed.
- Pin colors come from the board rather than the theme — a reader sees the same wire colors no matter which theme is applied.
- The designer shows a **Theme** selector in its toolbar; a custom theme name it doesn't know about is still preserved when you save.
