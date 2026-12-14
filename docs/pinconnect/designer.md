# The designer

The designer is where a board photo becomes a pinout. You load an image, draw a box over each connector, label the pins, and choose an interactive HTML page or a PNG diagram. It also writes a [board config](reference/board-toml.md) as you work, which you save so you can come back to the board later.

The designer runs the generator in your browser. The HTML you download matches what the `pinconnect` command produces from the same config and image settings.

## Running it

Use the hosted designer at **<https://pinconnect.isiks.tech>**. Nothing is uploaded: your photo and your config stay in the browser.

To run it yourself, install the tool and run it with no arguments:

```bash
pip install "git+https://github.com/xbst/PinConnect.git@master"
pinconnect
```

That picks a free port, opens a browser, and prints the address. Add `--port 8000` to choose the port, or `--no-browser` to leave the browser alone.

The designer must be served over HTTP. It fetches its runtime at startup, so opening `index.html` from disk does not work. To serve it with your own web server, see [serving the designer by hand](command-line.md#serving-the-designer-by-hand).

## The interface

![The PinConnect Designer with the sample board loaded: the connector list on the left, the board image top-right, and the connector editor bottom-right](../assets/pinconnect/designer-overview.png)

A toolbar across the top, and three panels whose dividers you can drag:

- **Toolbar**: Undo, Redo, Open Image, Open TOML, **Open HTML**, Save TOML, **Generate HTML**, **Export PNG**, a **Theme** selector, and **?** for the About box.
- **Connectors / TOML** (left): the **Connectors** tab has a **Board title** field, which sets the generated page's title in the browser tab, above the list of the board's connectors. It is selected on your first visit. The **TOML** tab holds the live, editable config. The designer remembers which tab you last used.
- **Board Image** (top right): your photo with connector boxes over it, **Save Image** and **+ Add Connector**.
- **Connector Editor** (bottom right): fields and pin list for the selected connector, and its jumper settings on a pin header. It takes all the room below the divider, and the connector drawing in it grows with it, so dragging the divider up gives a bigger drawing to work on.

You can load a photo while the renderer starts. **Open HTML**, **Generate HTML** and **+ Add Connector** become available when it finishes. **Export PNG** also needs a photo, so use **Open Image** even if your TOML already names the file.

The **Theme** selector sets the board's `theme`, which controls the colors, fonts and layout of the generated page, including the housing, cavity, outline and label colors of the connector drawings. The connector *shapes* do not change. The designer keeps its dark colors. Use **Generate HTML** to see the theme on the finished page. See [Themes](reference/themes.md).

## Open a saved pinout

Choose **Open HTML** on the toolbar and select a PinConnect page. The designer reads the file locally and restores the editable board. **Undo** brings back the previous board and photo together.

- Choose **Save TOML** to keep the recovered config.
- If the page embeds a photo, choose **Save Image** above the board to download the original image without the connector boxes. Keep it beside the TOML with the filename shown in `image`.
- If the page only links to the photo, the boxes appear on a blank board. Choose **Open Image** to supply the missing file.

Older pages show a warning because PinConnect has to infer some fields from the drawings. Check the connector types, pin rows and jumper settings before using the result. New pages store the supported board fields in the HTML. Keep your original TOML for comments and formatting, and keep any custom theme or connector files. See [command-line recovery](command-line.md#recover-a-board-from-html) for details.

## Workflow

### 1. Load a board image

Click **Open Image** and choose your photo, taken top-down. It sets the coordinate space for everything you place on it.

![A board photo loaded into the Board Image panel, before any connectors are added](../assets/pinconnect/workflow-1-image.png)

### 2. Add connectors

Click **+ Add Connector** in the connector list or board panel (it becomes **Cancel Draw**), then drag a box over a connector. Releasing the drag opens the **New Connector** dialog, where you set the **ID** (one is suggested; it must be unique and non-empty), an optional **Name** (defaults to the ID), and the **Type**, from the same grouped menu as the [connector editor's](#3-edit-the-connector). Click **Create** to place it, or **Cancel** to discard the box. Very small boxes are ignored, so drag a real rectangle rather than clicking.

Draw mode switches off after each connector, so click **+ Add Connector** again for the next.

![The board with a labeled box drawn over each connector](../assets/pinconnect/workflow-2-connectors.png)

The **Connectors** tab shows each connector's name, type, pin count, and symbol when set. The type is shown by its menu name, such as **2.54mm Dual Row**; hover it for the type's ID and group. Click a row to select that connector on the board and in the editor. Drag its handle to reorder the list, or use **Move Up** and **Move Down** for the selected connector; this also sets connector order in the generated pinout. Each row has **Duplicate** and **Delete** buttons. A duplicate keeps the pins and settings, gets a unique ID and name, and appears slightly offset on the board so you can move it into place. Reordering, duplicating, and deleting all support Undo and Redo.

In the board panel you can:

- **Select** a connector by clicking its box.
- **Move** it by dragging.
- **Resize** it using the handles on a selected box.
- **Delete** the selected connector with the `Delete` key, which is ignored while you are typing in a text field.
- **Zoom** with the mouse wheel, centered on the cursor, and **pan** by dragging with the middle or right mouse button, to line boxes up precisely.

On a phone or tablet, use a finger the same way: tap a box to select it, drag it to move it, and drag a handle to resize it; touching just outside a handle grabs it too. In draw mode, dragging anywhere on the board draws a new box; outside draw mode, swiping across empty board scrolls the page as usual. Pinch with two fingers to zoom the board, and move two fingers together to pan it.

### 3. Edit the connector

With a connector selected, the **Connector Editor** shows:

- **ID**: unique identifier.
- **Name**: the label shown on the diagram.
- **Type**: the connector type, which drives the rendered shape. The menu groups the types into **JST**, **Molex**, **Pin Header**, **Screw Terminal** and **Other**, and names each one plainly: the two-row 2.54 mm header is **2.54mm Dual Row** under **Pin Header**. The config stores the type's ID, here `HDR-254-2R`; the [built-in types](reference/connector-types.md#built-in-types) table lists both.
- **Orient.**: rotation, one of 0°, 90°, 180° or 270°.
- **Labels**: flat, staircase or staggered pin labels on horizontal connectors, to avoid overlaps.
- **Desc.**: an optional longer description.
- **Symbol**: an optional icon beside the connector on a diagram card or in the classic list and pinout. A named icon such as `power` or `fan`, a literal glyph, or `none`. The field suggests the built-in names as you type. See [`symbol`](reference/board-toml.md#symbol).

The preview underneath is drawn by the generator, so it is exactly the shape the finished pinout will contain.

![The Connector Editor showing the fields for the CAN connector, with its Type set to Micro-Fit 3.0 Dual Row (MX-F-2R) and a live preview of that type below them](../assets/pinconnect/workflow-3-connector.png)

### 4. Edit the pins

The **Pins** section lists the connector's pins in order:

- **+ Add Pin** appends a pin.
- Edit each pin's **name** inline.
- Click the **color swatch** for a preset or a custom hex value.
- Set the **row** (R1 / R2, plus R3 on types with a third row) on multi-row connector types.
- **Reorder** by dragging the handle.
- **Delete** with the × button.

Pin order in the list is the physical pin order in the output.

![The Pins list for the CAN connector: a drag handle, color swatch, name field, and row selector for each pin](../assets/pinconnect/workflow-4-pins.png)

### 5. Add jumper settings (pin headers)

A jumper header is read by position rather than by pin, so on the pin header types (the **Pin Header** group of the Type menu, `HDR-*` in the config) the editor adds a **Jumper settings** section below the pins, and numbers each pin in the list: those are the numbers jumpers use. Each setting is one way of fitting the header's jumpers, and becomes a button in the generated pinout. The [board TOML reference](reference/board-toml.md#connectorsetting) shows how common headers map to settings, from an on/off jumper to a microstepping table.

![The connector editor for a fan voltage selector in pick mode: the drawing with its pins numbered 1 to 6 and a jumper cap on pins 3 and 4, above three setting cards for 5V, 12V and VIN, with the 12V card active and its Pick button showing Done](../assets/pinconnect/workflow-jumpers.png)

- **+ Add Setting** appends a setting, in the same group as the last one.
- **Label** is the button's text, and **Group** makes settings into independent choices: settings with the same group are alternatives. Leave Group empty when the whole header is one choice.
- **Default** marks the setting the pinout opens on. Checking it clears it from the rest of the group.
- **Jumpers** lists the fitted jumpers as pin pairs, such as `1-2, 3-4`. Leave it empty for a setting with no jumper, such as "Off".
- **Pick** lets you build the jumpers on the drawing instead. The pins get their numbers, and clicking two neighboring pins adds the jumper between them, while clicking a pair that is already fitted removes it. A pair that is not next to each other is refused with a note. Click **Done**, or work in another setting, to finish.
- **Description** is optional text shown under the buttons while the setting is shown.
- **Reorder** settings by dragging their handle, or with `Alt+↑` / `Alt+↓` from anywhere in a setting. The order is the order of the buttons.
- **Delete** a setting with its × button.

Working in a setting shows it on the drawing, with the pins it leaves alone faded, as the generated pinout does. Deleting or moving a pin renumbers every jumper so it stays on the same pins, and a jumper on a deleted pin is removed, with a note saying which. A setting the generator would reject, such as a jumper between pins that are not neighbors, shows the generator's own message in place of the drawing. Changing a connector with settings to a type that is not a pin header keeps the settings and says why they no longer draw.

### 6. Edit the TOML directly (optional)

Open the **TOML** tab in the left panel for the fully editable **TOML Source** pane. The two directions stay in step: type there and the diagram updates, change something visually and the text updates. Useful for bulk edits or pasting in a config you already have. Switch back to **Connectors** whenever you want to browse the list.

Invalid or unfinished TOML keeps the source visible with an error and blocks visual edits until you correct it. Connector IDs must be non-empty and unique, including when you open a config or edit the source directly.

Visual edits, from picking a theme or opening an image to changing a connector, its pins or its jumper settings, rewrite only the values that change, so everything else, comments included, stays as written. Reordering and duplicating preserve each connector block's comments, formatting, and pin and setting tables. Comments between connectors travel with the following connector, and comments above a pin or a jumper setting travel with it; comments at the end of the document stay there. Put a comment inside a connector's block or inline with one of its fields if it must always travel with that connector. Deleting a connector, a pin or a setting removes the comments above it too. Duplicating copies the block and updates the copy's identity and position.

![The TOML Source pane showing the generated, syntax-highlighted config](../assets/pinconnect/workflow-5-toml.png)

### 7. Generate the pinout

Choose **Generate HTML** for an interactive page or [**Export PNG**](#export-a-png-diagram) for a still image.

![The Generate dialog showing a rendered pinout, with a theme selector, an embed toggle and a Download button](../assets/pinconnect/workflow-7-generate.png)

- **Theme** sets the board's `theme`, the same setting as the toolbar's selector, and re-renders, so the page you download always matches the config you save. Undo takes a change back once the dialog is closed.
- **Embed image** writes the board photo into the HTML. On, you get one self-contained file. Off, the file is far smaller but needs the photo beside it. The size beside the toggle is the size of what you are about to download.
- **Download** saves the page as `<image name>.pinout.html`.

Choose **Atlas** to preview [all connectors together](examples/jumpers.md#all-six-pinouts-in-atlas). The boxes you drew on the board determine how PinConnect groups and places the cards. Select a card to read it, change jumper choices and use [Save diagram as PNG](reference/themes.md#save-diagram-as-png) inside the preview to save a still image. The dialog's **Download** button saves the interactive HTML.

If the config cannot be rendered, the dialog shows why and Download is disabled until it can.

#### Export a PNG diagram

1. Load the photo with **Open Image** and click **Export PNG** on the toolbar. The preview shows all connectors together, even if the board's HTML opens only in classic view.
2. Choose any bundled **Theme** and select **Light** or **Dark** under **Colors**. These choices apply only to the PNG. Your board config and HTML stay the same.
3. Choose any jumper settings you want to show. Changing the theme rebuilds the preview and restores the starting settings.
4. Click **Save diagram as PNG** or tap the download icon. On a phone, choose **Download PNG** or **Open PNG**. The [saved image](reference/themes.md#save-diagram-as-png) includes the entire diagram even when you zoom in.

![The Export PNG dialog showing the full connector diagram in Ocean with dark colors and the Save diagram as PNG button](../assets/pinconnect/workflow-7-png.png)

### 8. Save the config

Click **Save TOML**, and keep the file with your board photo.

For the next revision, use **Open TOML** and **Open Image** to load your source files, or [open a saved pinout](#open-a-saved-pinout) if you only have the HTML.

If you close or reload the tab with changes you have not saved, the browser asks you to confirm first. It compares against the last config you saved or opened, so opening one and closing again straight away does not ask.

![The toolbar with Open HTML, Save TOML, Generate HTML and Export PNG](../assets/pinconnect/workflow-6-save.png)

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` or `Ctrl+Shift+Z` | Redo |
| `Ctrl+S` | Save TOML |
| `Ctrl+D` | Duplicate the selected connector |
| `↑` / `↓` | Select the previous / next connector while the list has focus |
| `Home` / `End` | Select the first / last connector while the list has focus |
| `Alt+↑` / `Alt+↓` | Move the selected connector up / down while the list has focus, or a jumper setting up / down from anywhere in that setting |
| `Delete` | Delete the selected connector |

Use `Cmd` in place of `Ctrl` and `Option` in place of `Alt` on macOS. Undo and Redo are also toolbar buttons. While you are typing in a text field, Undo takes back that typing first, and Redo puts it back. Duplicate and Delete are ignored while you are typing in a text field or using a select menu, and all of these are ignored while a dialog is open.

## Troubleshooting

### "Renderer unavailable" in the toolbar

The designer downloads its Python runtime from `cdn.jsdelivr.net` on first load. If that host is blocked by a network policy, an extension or an offline machine, nothing can render: **Open HTML**, **Generate HTML**, **Export PNG** and **+ Add Connector** stay disabled and connectors show as "Unknown type" instead of drawings.

Allow `cdn.jsdelivr.net`, or use the [command line tool](command-line.md), which needs no network at all. Hover the message for the underlying error.

If you serve the designer folder yourself, the same message means its payload, `pinconnect.zip`, is missing from beside `index.html`. See [serving the designer by hand](command-line.md#serving-the-designer-by-hand).

### The connector types I need are missing

The designer offers the connector types bundled with PinConnect. It cannot read a type you have written into a board's own `connector_dir`, because that folder is on your disk and the designer only has the config text.

Such a board still renders, but **with the bundled definition of any type whose name it shares**, which is not what `pinconnect` would produce. Both previews warn you when this happens. Render those boards with the command line tool, and see [connector types](reference/connector-types.md) for adding a type to the bundled library instead.

The same applies to a theme in a board's own `theme_dir`.

### The board image is missing from the downloaded page

You turned **Embed image** off, which leaves the page loading the photo from beside it by the path in the config. Either keep the two files together, or download again with the toggle on.
