---
description: "The WebFlash site's top bar and status chip, the step bar, page 1 (Klipper, Kalico, None and Katapult), what Next downloads, every way to pick a version, and the About box."
---
# Firmware

This page covers what is always on screen (the top bar and the step bar) and the site's first step, **Firmware**: what to flash, which versions, and what the site downloads before it can configure them. The last sections describe the version list in full and the About box.

## The top bar

![The top bar with the status chip's popover open: rows for Python, Sources and Compiler, each with what it has loaded](../../assets/webflash/site-status-chip.webp)

From left to right:

- **The status chip** sums up what the site has loaded: "Not loaded", what is loading and how far ("Sources: 45%"), "Partly loaded", "Ready" once Python and the sources are in, or what failed ("Python failed"). Click it for its popover, which has one row per part:
    - **Python**: the Python runtime ([Pyodide](https://pyodide.org), about 7 MB) and the `webflash` package, which configure and build the firmware. It starts the first time something needs it, not when the page opens. If it fails to start, the row shows the reason and **Try again**.
    - **Sources**: the source snapshot of each project being configured, with its version and size, and whether it came from the browser's cache.
    - **Compiler**: clang and lld for Arm, built to WebAssembly, with the number of compiler workers running once a build has started them. It is marked "cached" when the browser holds it already.
- **Open TOML** opens a [board TOML](../reference/board-toml.md), with its image and its firmware file if it names them (pick them together). It loads the board's configuration and goes to Configure, or to Flash for a board that flashes a prebuilt file.
- **Open .config** starts a new board from a Klipper, Kalico or Katapult `.config` or defconfig, or from a firmware's and Katapult's together. See [Open .config](configure.md#open-config).
- **Upload firmware** skips to Flash with a file you have (`.bin`, `.hex`, `.uf2` or `.elf`). See [Flash](flash.md).
- **?** opens [About](#about).

On a narrow screen the buttons shorten to **Open**, **.config** and **Upload**.

## The step bar

The bar at the top of the box names the five steps: **Firmware**, **Configure**, **Build**, **Flash** and **Embed**. The steps before the current one are links back to them; the steps after it are plain text, since each needs the one before. **Embed** is a link from every step, because making a card needs no build. For a board TOML that flashes a prebuilt file, Configure and Build are left out.

Each step's footer has **Back**, a hint, and the button that moves on. Moving between steps adds an entry to the browser's history without changing the address, so the browser's Back and Forward buttons move between steps too, and a shared link (an "Open in WebFlash" link, `?config=`) keeps working.

## What to flash

![Page 1 of the site: Klipper picked in the firmware switch, the Katapult bootloader ticked, a version picker beside each, and the download hint by the Next button](../../assets/webflash/site-firmware.webp)

Page 1, "Flash your board", has two rows:

- **Firmware**: **Klipper**, **Kalico** or **None**, each Klipper or Kalico with a **Version** picker beside it. Kalico is a Klipper fork.
- **Katapult bootloader**: a checkbox, with its own **Version** picker once ticked. Katapult is a bootloader that sits at the start of flash and lets you update the firmware later over USB, UART or CAN without pressing buttons.

What the two rows make:

| Firmware | Katapult | What WebFlash configures, builds and flashes |
|---|---|---|
| Klipper or Kalico | unticked | The firmware alone. |
| Klipper or Kalico | ticked | Katapult and the firmware together: one Configure page with the options both use set once, two builds, and one flash that writes both where the chip's ROM bootloader allows it. See [Configure](configure.md#klipper-or-kalico-with-katapult). |
| None | ticked | Katapult alone, for a board that only needs the bootloader. |
| None | unticked | Nothing: **Next** stays disabled and the hint says "Pick at least one." |

Ticking or unticking Katapult after configuring has started loads or drops it at once; the options the firmware and Katapult share follow the firmware's. Going from None back to Klipper or Kalico brings back the firmware as you had configured it.

Under the rows are three links:

- **Open a board TOML**, the same as **Open TOML** in the top bar.
- **Open a .config**, the same as **Open .config**.
- **Flash a file you have**, the same as **Upload firmware**.

The folded **Versions and licenses** at the bottom shows what [About](#about) shows, without its introduction.

## Next: the downloads

Nothing heavy downloads until you click **Next** on page 1. The hint beside it says what Next downloads and how much, for example "Next downloads Python, the sources and the compiler (about 30 MB, once)." Clicking it is the go-ahead:

1. **Python** starts (about 7 MB from the jsDelivr CDN, the first time).
2. **The sources** of each project you picked download: the core bundle of each version's source snapshot, which holds what configuring needs (a megabyte or two). The library bundles a build needs (`lib/<dir>` folders, such as an MCU vendor's headers) come later, with the build.
3. **The compiler** (about 24 MB) downloads in the background while you configure, so the first build does not wait for it.

The browser keeps all of them. When they are cached already the hint says "Everything is in this browser already.", and a visitor who has configured in this browser before finds the configuration loading behind page 1 as soon as the page opens. About's **Clear cache** forgets the compiler and the sources.

The site then moves on to [Configure](configure.md).

## Versions

Every version picker on the site (page 1's, Embed options', and a card's) is the same searchable list. Click it, or type into it, to open it.

![A version picker open: the Latest group, Releases with Newest release on top, Branches, and Older commits labeled by their git describe string](../../assets/webflash/site-version-picker.webp)

The list has four groups:

- **Latest**: the newest snapshot of the project's default branch (`master` for Klipper and Katapult, `main` for Kalico), with its `git describe` string and date.
- **Releases**: **Newest release**, then the project's newest tags, newest first: Klipper's and Katapult's three newest, Kalico's six newest monthly releases.
- **Branches**: other branches WebFlash keeps, such as Kalico's `bleeding-edge-v2`.
- **Older commits**: every commit of the default branch from the last 365 days for Klipper and Kalico, and the last 730 days for Katapult, newest first. Each one is labeled with its `git describe` string, as Mainsail and Fluidd show a version (`v0.13.0-245-g61c0c8d`: 245 commits after the `v0.13.0` tag, at commit `61c0c8d`). The list shows 50 at a time; type to narrow it. This group downloads its own list (about 40 KB) the first time a picker opens.

A commit that leaves the window, or a tag pushed out by newer ones, stays listed for 30 more days, so a board TOML pinned to it keeps working for a while.

### Latest and Newest release

**Latest** and **Newest release** do not name one commit: they follow the project. Latest is the default branch's snapshot when it passed WebFlash's build check, else the newest snapshot that did. Newest release is the newest tag that passed. A board TOML saved with either one (`version = "latest"` or `"release"`) moves on with the project, so a card made from it builds the current firmware. Pick a release, a branch or an older commit to pin the version instead. See [`[firmware]`](../reference/board-toml.md).

### Checked and unchecked

WebFlash keeps a snapshot of each version's sources, and checks every new snapshot before it is offered as Latest or Newest release: it builds the snapshot natively with GCC for every chip and flashing path in its test matrix that the version supports, and compares its own reading of the Makefiles with the real `make`. A snapshot that passed is checked.

A snapshot that failed, or that was not checked yet, is still listed, with an **unchecked** badge beside the picker when it is selected and a note on its row ("Failed the snapshot check: it may not build." or "Not checked: it may not build."). It may still build: Klipper `v0.11.0` and `v0.12.0`, for example, cannot link some Cortex-M rows with a current GCC (an upstream bug fixed after `v0.12.0`) but build with the browser's clang. Latest and Newest release never pick an unchecked snapshot.

### Typing and pasting a version

Type into the picker to filter the list by name, `git describe` string or commit hash. The arrow keys move through it, Enter picks, and Escape closes it.

To build exactly what your printer's host runs, paste the version Mainsail or Fluidd shows for Klipper or for an MCU. The picker reads:

- a `git describe` string: `v0.13.0-245-g61c0c8d`;
- the same with `-dirty`, which means the host's checkout has local changes: the picker picks the clean commit and says so;
- a bare commit hash, 7 to 40 hex digits;
- an MCU's version with Klipper's build stamp after it (`-20261101_120000-host`): the stamp is ignored, with a note.

A pasted version is picked at once. When WebFlash keeps that commit, the picker picks it. When it does not (a commit older than the window, or one on a branch WebFlash does not keep), it picks the closest older kept commit on the same tag, the one with the largest commit count not above yours, and says so under the picker, for example "Closest kept: v0.13.0-240-g5f3e2a1b9." When that commit is the head of a branch other than the default, the note names the branch, since a describe string does not say which branch it came from. A bare hash names no tag, so it picks only the commit itself; when WebFlash does not keep it, the picker says so.

![The version picker after a Mainsail version was pasted into it: the closest kept commit picked instead, badged unchecked, with the note "Closest kept" under it](../../assets/webflash/site-version-closest.webp)

If the older commits are still loading, Enter and a paste wait for them. If their list could not load, the open picker says why, with **Try again**.

On a card, the board's author may offer only some versions. There the picker matches only among those, and the note reads "Closest offered: …". A pasted version that is older than every version offered, or on a tag none of them is on, gets a sentence saying so instead.

## About

![The About dialog: the versions of WebFlash, Python, the toolchain and the sources, the Build section with the compiler worker count and the cache size, and the licenses](../../assets/webflash/site-about.webp)

**?** in the top bar opens About. It holds:

- **Versions**: WebFlash, Python and Pyodide, the toolchain (its release, the LLVM and Arm Toolchain for Embedded versions, its size and whether it is in the browser's cache), and the source snapshots loaded.
- **Build**:
    - **Compiler workers**: how many compiles run at once. **Automatic** is one per CPU core but one, at most 4, halved on a computer that reports less than 8 GB of memory; the line under it says what the browser reports. Each worker holds its own compiler and a copy of the sources, so more workers use more memory. The choice is kept in this browser.
    - **Kept in this browser**: how much the download cache holds, and how much room the browser allows.
- **Licenses** of WebFlash and everything it runs, and the compiler's own license files once it has loaded.
- Links to this documentation and the source on GitHub, and **Clear cache**, which forgets the downloaded compiler and sources, so the next use downloads them again (and the next build asks first).
