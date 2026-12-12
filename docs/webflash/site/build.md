---
description: "The WebFlash site's Build step: when it starts, the rows and their files, the downloads, the time, the Memory table, the log, Cancel and Rebuild, the compiler workers, and what a failed build means."
---
# Build

The **Build** step compiles the configuration from [Configure](configure.md) in the browser: the project's own Makefiles, read by WebFlash's build engine under Python, with every compile and link run by clang and lld built to WebAssembly. Nothing is sent to a server. With Katapult beside the firmware, it builds both, Katapult first.

![The Build step after a build: a row for Katapult and one for Klipper, each Done with its files as buttons, the prerequisites line above them and the time it took](../../assets/webflash/site-build.webp)

## When it starts

The build starts by itself when you arrive from Configure (its **Build** button) or from a step before it, as soon as everything it needs is loaded. It does not start again when the builds on record still match the configuration, and coming back to it from Flash or Embed starts nothing. **Build** in the footer starts one by hand; once there is a build, it reads **Rebuild**.

**Next** goes on to [Flash](flash.md) once every firmware the configuration builds has a build that still matches it.

## The step

From the top:

- **The clock**: "Building · 2.3 s" while it runs, then "Built in 4.8 s, downloads included." The time is the whole wait from the click, so a first build that waited for the compiler counts that wait. Hover it for the compile time alone ("Compiling took 4.1 s (Katapult 1.6 s, Klipper 2.5 s).").
- **The prerequisites line**: **Python**, **Sources** and **Compiler**, each checked off once it is ready, with the compiler's download progress while it loads.
- **One row per firmware**: Katapult first, then Klipper or Kalico. Each row names the project and its version (the `git describe` string once built), a status ("Waiting", the current step, "112 / 196 files", "Done", "Failed", "Cancelled") and a progress bar. A finished build shows its files under it.
- **Memory** (folded): how much flash and RAM each build uses. See [Memory](#memory).
- **Log** (folded): the build's steps, then every command it ran and their output, with the line count and **Copy**. It opens by itself when a build fails.
- **The library line**: which library bundles the build needs (a vendor's headers under `lib/`, for one), their sizes and whether the browser has them, or "No library bundles needed."

## The files

Each finished row shows its files as buttons with their sizes. Click one to download it; hover it for what it is. The first one, the file you flash, is highlighted. A Klipper build gives:

| File | What it is |
|---|---|
| `klipper.bin` | The firmware image, for STM32, LPC176x and most other chips. |
| `klipper.uf2` | The firmware as a UF2, for an RP2040 or RP2350's BOOTSEL drive. |
| `klipper.elf` | The linked ELF, with its symbols and debug information. |
| `klipper.dict` | The message dictionary the host software reads from the firmware. |
| `.config` | The full configuration, as `make olddefconfig` writes it. |
| `defconfig` | Only what differs from the defaults, as `make savedefconfig` writes it (what a board TOML's `defconfig` holds). |

A Katapult build gives `katapult.bin` (and `katapult.uf2` on an RP2040), `katapult.elf`, `deployer.bin` when **Build Katapult deployment application** is set to anything but **Do not build** (a program that, run from the bootloader already on the board, replaces it with Katapult), and its `.config` and `defconfig`, downloaded as `katapult.config` and `katapult.defconfig`.

Exactly which files a build makes is up to the project's Makefiles for that chip. When you change the configuration after a build, the files stay, tagged **earlier configuration**, until you build again.

The Flash step offers these builds only while each one still matches the configuration (the same project, version and `.config`). Opening another board TOML clears them from the Flash step; the Build step keeps their files, tagged.

## Memory

![The Build step with Memory open: a table for Katapult and one for Klipper, each with Flash and RAM rows, a bar, the bytes used of the region and a percentage](../../assets/webflash/site-build-memory.webp)

**Memory** holds one table per build, with a row per memory region of the chip's linker script (Flash and RAM first), a bar, the use ("46 KB of 120 KB") and a percentage. A Flash bar turns to a warning at 90%.

- **Flash** counts the image as it is loaded into flash, by load address. The linker's own table counts by run address, which is wrong for chips that copy their code to RAM: an RP2040 or RP2350 build runs from RAM, and the linker would count only its boot code in flash. When the two differ, the log has a line with both figures.
- **RAM** is counted as the linker counts it, up to the end of the stack, which the firmware places at the end of RAM. A full RAM row is normal.
- **Katapult's flash row** is measured against Katapult's own space, the flash below the application address, rather than the whole flash its linker script names: "4 KB of 8 KB" for a Katapult with an 8 KiB application offset. Katapult's own build script is what enforces that limit, so this is the number that matters. Hover the row for what it measures.

clang's code is larger than GCC's, up to about 45% on the Cortex-M3, M4 and M7 chips. Every chip WebFlash tests fits its flash, but a firmware with many optional features on a small chip may not; see [How it builds](../how-it-builds.md).

## Downloads

The build needs the compiler (about 24 MB), each project's sources and the library bundles its Makefiles name. Page 1's **Next** is the go-ahead for all of them, and the compiler downloads while you configure. Everything is kept in the browser's cache and checked against its published size and SHA-256 before it is used, so a later build downloads only a library bundle it has not seen before.

A build nothing has agreed to yet (after About's **Clear cache**, or for a board TOML opened in a new browser) first lists what it downloads, with sizes: "The build downloads 26.3 MB, once:", the compiler, each project's sources, each library bundle. **Download and build** starts it; **Not now** leaves it. Once the compiler is in the browser's cache, builds start without asking.

A download that breaks off says which file and how far it got, and keeps nothing of it: **Build** tries again.

## Cancel and Rebuild

**Cancel** stops the build. The compiles in flight stop with their compiler workers, which start again with the next build. A cancel during the compiler's download, or a bundle's, ends the build at once while the download finishes in the background, so the cache stays whole. With Katapult and the firmware, a build that finished before the cancel is kept: Katapult's row can read "Done" and Klipper's "Cancelled".

**Rebuild** builds every firmware again, Katapult and Klipper both, even when only one of them changed. Its tooltip says when the configuration has changed since the last build.

While a build runs, configuring is locked: the options, Undo and Redo, and the version pickers wait for it.

## Compiler workers

The compiles run in parallel in compiler workers, each holding its own copy of the compiler and the sources. By default there is one per CPU core but one, at most 4, and half that on a computer that reports less than 8 GB of memory. **Compiler workers** under About (and page 1's **Versions and licenses**) sets the number. Fewer workers use less memory; more build faster on a machine with cores to spare. A build takes a few seconds on a recent desktop.

## The same bytes as the command line

A build in the browser is the same WebAssembly compiler running the same commands as `webflash build --toolchain wasm-node`, which runs that compiler under Node, and the two give byte-identical files. So a firmware built on the site can be reproduced exactly from its `.config`. [How it builds](../how-it-builds.md) explains how, and how WebFlash compares its builds with GCC's.

## When a build fails

The **Build** button is disabled while something is missing, and its tooltip, or the line under the rows, says what:

- "Load the configuration first.": the sources have not loaded (see [Configure](configure.md#before-the-configuration-loads)).
- "Working out what the build needs…": WebFlash is reading the Makefiles for the files the build needs. It takes a moment after every change.
- "Atmega AVR firmware cannot be built in WebFlash: it builds for Arm chips only (STM32, RP2040/RP2350, LPC176x, SAM/SAMD, HC32F460)": the configuration is for an architecture WebFlash does not build (Atmega AVR, Beaglebone PRU, Allwinner AR100, Linux process, Host simulator). Klipper's own default architecture is AVR, so a `.config` loaded without its chip lines lands there. Pick the Arm chip your board has on Configure.
- "This snapshot of Klipper lacks …, which the build needs.": the version's source snapshot leaves out a library the configuration uses. Pick another version, and report it.
- "Could not work out what the Klipper build needs: …": the Makefiles could not be read for this configuration; the rest of the sentence says why.

A build that starts and then fails marks its row **Failed**, opens the log, and shows "The build failed" with the command that failed, its exit code and its output. That is usually a configuration the project itself cannot build (two options that conflict, a feature too large for the chip), and the same `.config` fails the same way with `make`. Other errors:

- "No compiler is published at …": the site has no compiler to download from where it runs (a local copy started without the toolchain, for example).
- "… It may have run out of memory: set fewer compiler workers under Versions and licenses.": a compiler worker stopped during the build. Set fewer workers and build again.
- "… did not download completely (its content does not match its name). Try again.": a download was damaged on the way. Build again; it is fetched afresh.

[Troubleshooting](../troubleshooting.md) has more.
