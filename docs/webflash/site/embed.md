---
description: "The WebFlash site's Embed step: Embed options and the setups editor, the .config and TOML tabs, Copy link, Save TOML and Generate."
---
# Embed

The Embed step turns the board you configured into a card for your docs. It holds everything the [board TOML](../reference/board-toml.md) says besides the configurations themselves: the page's title and photo, the setups the reader picks from, the versions and flashing methods offered, and the options the reader may change. From here you save the TOML and generate the page.

The step bar links to **Embed** from every step, so an author who opens a board TOML can come here without building anything. The step is titled "Embed this board" and has three tabs, **Embed options**, **.config** and **TOML**; the site remembers which one you used last. Its footer holds **Back**, **Save TOML** and **Generate**.

![The Embed step's Embed options tab: the Page section with the title, description, photo and theme, the list of setups the reader picks from with their summary lines, and the Versions section](../../assets/webflash/site-embed-options.webp)

## Embed options

Every field writes into the board TOML as soon as it changes, and the [TOML tab](#the-toml-tab) shows the result. Every change is one step of Undo: `Ctrl+Z` outside a text field, `Ctrl+Y` or `Ctrl+Shift+Z` to redo, or the **Undo** button under the setups. While a build runs, Undo and the setups editor's buttons are disabled.

### Page

| Field | Writes | Notes |
|---|---|---|
| **Title** | `[board] title` | Required. Clearing it puts back the title it had. |
| **Description** | `[board] description` | `**bold**`, `` `code` `` and `[links](https://…)` work. |
| **Photo** | `[board] image` | A file beside the TOML, such as `board.png`, or a URL. |
| **Theme** | `[board] theme` | The bundled themes. Python lists them, so the list loads the first time you open the select, starting the Python runtime if it is not running yet. A theme that is not bundled stays in the list under its own name. |

The **Theme** select and Generate's are the same setting, so the TOML you save renders to the page you download with the command line too. See [Themes](../reference/themes.md).

### Setups the reader picks from

A setup is one way the board is built and connected: its configuration, Katapult's beside it when it has one, and its own flashing methods. A card whose TOML has two or more setups asks the reader which one to build, in its Setup step; with one, it has no Setup step. A board TOML writes several setups as repeated `[[setup]]` tables, and a lone setup with nothing more than a configuration as `[config]`.

Each setup is a row:

- **↑** and **↓** reorder the setups, which is the order the card shows them in. Configure keeps editing the same setup.
- The **title**, edited in place. The setup Configure edits has an **In Configure** badge beside it.
- A **summary line** under the title, such as "Klipper + Katapult · CAN PB0/PB1 · 8 KiB offset · 1 reader option": the firmware, the interface, the bootloader offset, the [options](#options-the-reader-can-change) that apply to it and its own flashing methods. It reads the setup's full `.config` once you have configured that setup in this page, and its defconfig before that, so a setup you have not loaded that keeps the default interface shows none.
- The **description**, edited in place.
- **Edit** loads the setup into Configure and goes there. The Configure step then has a **Back to Embed** button beside Build, which comes back here without building; it goes once you leave Configure.
- **×** removes the setup.

Under the list, a one-line note says what the last change did ("Edit loads a setup into Configure." until you change something).

#### Adding a setup

**+ Add the current configuration** copies the setup Configure edits, both its configuration and Katapult's, with its own flashing methods, and adds it at the end. An option limited to the setup you copied applies to the copy too. The copy becomes the one Configure edits, and its title is selected so you can type its name straight away. Change its configuration on [Configure](configure.md#setups), then come back.

A board with several setups needs a title for each, since the reader picks by it, so adding a second setup to a lone untitled one titles the first "Setup 1". New ones are "Setup 2", "Setup 3" and so on.

#### Titles and ids

Every setup has an `id` (lowercase letters, digits and `-`), which `[[option]] setups` uses to name it. A setup made here, and the one setup of a `[config]` TOML, gets an id that follows its title: its lowercase words joined by `-`, at most 32 characters, with `-2`, `-3` added when another setup has it. Retitling it changes the id, and every `[[option]] setups` list that names it follows. A setup whose id an opened TOML gave it keeps that id whatever its title. Hover a row to see its id.

With several setups, a cleared title is refused with "A setup needs a title." The lone setup of a new board, or of a TOML that has a `[config]` table, may lose its title, and the TOML goes back to `[config]`; it may not while it has a description ("A setup with a description needs a title: clear the description first.") or its own flashing methods. A TOML opened with `[[setup]]` tables keeps them, so its setups always need a title. A description needs a title first.

#### Removing a setup

**×** removes a setup. A board TOML keeps at least one, so the last one's **×** is disabled. Options that applied to that setup alone go with it, and the note says so; `[katapult]` goes too once no setup has Katapult. When the setup you removed was the one in Configure, the next one loads.

### Versions

| Field | Writes |
|---|---|
| **Firmware the reader may pick**: Klipper, Kalico | `[firmware] projects` |
| **Starts with** | `[firmware] version` |
| **The reader may pick**: **All**, **Releases only**, or **These:** with a list | `[firmware] versions` |

The firmware the card starts with is the one picked on [page 1](firmware.md), and it is always offered, so its box cannot be unticked. Katapult's box is for a board that is Katapult alone; beside Klipper or Kalico it is disabled, and a card offers Katapult alone as **None** with its Katapult checkbox when you offer Katapult below.

**Starts with** is the same version picker as page 1's: latest, the newest release, a branch, a tag or an older commit, and a version pasted from Mainsail or Fluidd. Picking a version here switches the board to it, as page 1's picker does. **These:** lists the branches and tags with a box each; the version the card starts with is always in the list, and its box stays ticked.

The Katapult part follows, for a firmware:

- **Offer Katapult** adds `[katapult]` and gives the setup Configure edits a Katapult configuration, as page 1's checkbox does. Unticking it takes Katapult out of the TOML, from every setup.
- **Ticked when the card opens** writes `[katapult] default`: whether the card's Katapult checkbox starts ticked. The site itself always opens such a TOML with Katapult ticked, since unticking it there would delete the setup's Katapult configuration.
- Katapult's own **Starts with** and **The reader may pick** write `[katapult] version` and `versions`.

### Flashing methods

The folded **Flashing methods** section sets which methods the card's Flash step offers and in what order. Its summary shows the list, or "from the configuration", and how many setups have their own.

With several setups, or one setup that has its own methods, a **For** select picks what you edit: **Every setup** (`[flash] methods`) or one setup (its `methods`). Then:

- **From the configuration** (for every setup) leaves `[flash] methods` out: each build offers what its `.config` allows, in the order the [Flash step](flash.md) uses.
- **As for every setup** (for one setup) leaves its `methods` out, so it follows `[flash] methods`.
- **These, in order:** writes a list. It starts as what the configuration allows, for you to untick and reorder with the arrows; a list keeps at least one method.

| Method | Id |
|---|---|
| STM32 DFU (USB) | `dfu` |
| RP2040 / RP2350 BOOTSEL (USB) | `picoboot` |
| UF2 file to the BOOTSEL drive | `uf2` |
| Katapult (USB or serial) | `katapult` |
| Katapult over CAN | `katapult-can` |
| Download the firmware | `download` |

Under the methods, a box per method holds the instructions the card shows before **Connect** (`[flash.instructions]`), in place of the default steps. They are the same for every setup, and `**bold**`, `` `code` `` and links work. With methods from the configuration, only the methods that have instructions show a box; **Add instructions for…** adds one for another. [Flashing methods](../flashing.md) describes each method.

### Options the reader can change

The folded **Options the reader can change** section is the [Configure](configure.md) tree again, for the setup Configure edits, with a box beside each option: tick it to let the reader change that option on the card (an `[[option]]` table). It needs a loaded version; until then it says "Load a version on Configure to list the options." Search works as on Configure.

Under each ticked option:

- **Label**: what the card calls it. Empty, the card uses the Kconfig prompt, shown as the placeholder.
- For a choice, such as the communication interface: **Offered, with the reader's label**, a box and a label for each member. A choice offers at least one member, and with every member ticked the TOML lists none, so the card offers whatever the version has.
- For a number or a text, such as the CAN bus speed: **Values offered**, a value and a label per row, and **Add a value**. The heading gives the symbol's range when it has one. An int or hex value the symbol refuses is marked and never written. With no values, the reader may type any value the Kconfig takes.
- **Help**: a sentence shown under the option. Empty, the card shows the Kconfig help once the configuration loads.
- **Applies to**, with several setups: the setups whose card shows the option (`[[option]] setups`). An option applies to at least one.

An option without `values` cannot be offered as a list before the card has loaded the configuration, since only the Kconfig knows what fits: the card shows it read-only with a **Change** button, which starts the downloads, and lets the reader change it once the configuration has loaded. [The generated page](../reference/page.md) shows how each kind reads on the card.

An option of the edited setup whose symbol the loaded version does not have is listed apart ("Not in" and the version), with **Remove**. It stays in the TOML until you remove it, since another version may have it.

### Card behavior

The folded **Card behavior** section lists the theme's behaviors: whether the log is open at the start, the photo shown, the card compact, the version selects shown, a confirmation asked before flashing, the text size and the widest the card gets. It is read-only and says "Set by the theme.": a board TOML cannot set them. To change them, use or write a theme with a [`[behavior]` table](../reference/themes.md#behavior).

## The .config tab

The **.config** tab shows the configuration Configure edits, read-only, refreshed after every change: the full `.config` as `make olddefconfig` writes it, or with **Minimal (defconfig)** ticked, the defconfig as `make savedefconfig` writes it, which is what the setup's `defconfig` holds in the TOML. The line beside it names the version it came from, or says "As the board TOML says (not loaded into a version yet)" for a defconfig that has not been loaded. The site remembers the Minimal box.

With Katapult configured beside the firmware, a select picks which project's file the tab shows: the firmware's or Katapult's. **Copy** and **Download** take what is shown (`.config`, `defconfig`, `katapult.config` or `katapult.defconfig`).

## The TOML tab

The **TOML** tab shows the board TOML exactly as **Save TOML** writes it, read-only: the site writes it from what you set in every step, so you change it there rather than in the text. The bar above it names the file, and the files opened with it or attached in Generate ("with board.png"). **Copy** copies the text.

The text is written fresh, in the order of the [board TOML reference](../reference/board-toml.md#how-the-toml-is-written), with keys that hold their default left out. A TOML you opened keeps its values but not its comments or layout; the line under the text says so ("Opened can-toolhead.toml; Save TOML writes this text, without its comments."), or lists the warnings the file raised.

### Copy link

**Copy link** copies the TOML's "Open in WebFlash" link: the WebFlash site with `#toml=` and the TOML's text, base64url-encoded, after it. Whoever opens it gets this board on the site as you left it, on Configure (on Flash for a `[prebuilt]` board). The site is the one the TOML's `engine_url` belongs to: <https://webflash.isiks.tech> unless you set another. The link holds the whole TOML, so a long configuration makes a long link.

## Save TOML

**Save TOML** in the footer, or `Ctrl+S` from any step, saves the board TOML under the name it was opened with (`board.toml` for a new board). Chrome and Edge ask where to save it; other browsers download it. Python writes it when it is running, and the page writes the same text when it is not, so saving never waits for a download.

Leaving the page with unsaved changes asks first.

## Generate

**Generate** renders the card's `.webflash.html` file in the browser. The first time, it starts the Python runtime.

![The Generate dialog: the theme select, the -i checkbox, Copy link, Download TOML and Download HTML across the top, the files the TOML names, and the preview of the card below](../../assets/webflash/site-generate.webp)

- **Theme** sets `[board] theme`, as Embed options' select does, and renders again. A theme the site does not bundle is listed as "(not bundled)", and the dialog says to render with the command line beside its file instead.
- **Embed the image and firmware file (-i)** puts the photo and a `[prebuilt]` board's file inside the page, so it is one self-contained file. It is enabled only when every file the TOML names is here: opened with the TOML, or attached. Otherwise the line under the preview says which to attach ("To embed them, attach board.png."); a TOML that names no file has nothing to embed. It ticks itself once the last file is attached.
- **Files the TOML names** lists the photo and the firmware file, each "attached" with its size or "not attached". **Attach files…** adds them: pick them under the names the TOML gives them.
- With several setups, a line names them: "The reader picks from 2 setups: “CAN bus, with Katapult”, “USB, no bootloader”."
- Warnings the TOML raises show above the preview.
- **Copy link** copies the "Open in WebFlash" link, as the TOML tab's does. **Download TOML** downloads the board TOML.
- **Download HTML** downloads `<name>.webflash.html`. The bar shows its size.

The preview is the card itself. You can pick setups and options and build as a reader would. The site renders the preview separately with `engine_url` pointing at its own runtime and every attached file inside it. It leaves out a photo you have not attached.

**Download HTML** saves the original render. To get the same bytes, run the command shown below the preview with the same WebFlash version, TOML, theme and assets. The command includes `-i` when the box is ticked. Only the command line can load a [board-local theme](../reference/themes.md#creating-your-own-theme).

[Embedding a card](../embedding.md) takes the page from here to a docs site, and [The generated page](../reference/page.md) describes what is in it.
