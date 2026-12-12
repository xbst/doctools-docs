---
description: "The WebFlash site's Configure step: the menuconfig options, Klipper or Kalico configured with Katapult, switching versions, Undo, Reset, setups, Load .config and Open .config, and what WebFlash can build."
---
# Configure

The **Configure** step shows every option `make menuconfig` would show for the project and version you picked on [page 1](firmware.md), read from that version's own Kconfig files. Setting an option here is setting it in the project's own configuration tool: the answer comes from kconfiglib, the same library `make menuconfig` runs, so what is offered, hidden or refused is exactly what the project allows.

Its title says what it sets up ("Set up Klipper", "Set up Klipper and Katapult"), and the line above the options names each version loaded, with its `git describe` string and an **unchecked** badge for a snapshot that has not passed WebFlash's build check (see [Checked and unchecked](firmware.md#checked-and-unchecked)). The footer's **Build** button goes on to [Build](build.md); its hint says "Next builds Klipper here, in your browser."

## The options

The options are laid out as menuconfig lays them out:

- **Menus** are sections you open and close. They start folded; the site remembers which ones you opened or closed, per project, in this browser.
- **Choices** (one of several, such as the processor model) are a select, or radio buttons when there are two or three.
- **Bools** are checkboxes, **ints** and **hex** values are text fields checked as you type ("Enter a whole number.", "Enter a hex number, like 0x8000.", or the range the option allows), and **strings** are text fields.
- An option that depends on the one above it sits indented under it, as in menuconfig.
- **?** beside an option shows its help text. Hovering its prompt shows what it depends on.

Only what menuconfig would show is shown: an option appears once what it depends on is set. On a new board, **Enable extra low-level configuration options** is on, since several options a board needs (the clock reference, for one) are behind it.

The search box above the options (or `/` anywhere on the page) filters them by prompt, symbol name and help text, opens the menus that hold a match, and counts them ("3 matches, 7 hidden"). Matches that are hidden by the current options (an option for another chip, say) are listed under the options with what they depend on. Escape clears the search.

An option tagged **embed option** is one you exposed in [Embed options](embed.md): the reader of your board's card can change it there.

## One project alone

With one project picked (Klipper, Kalico, or Katapult alone), the step shows that project's options as menuconfig does. Every change goes straight to the engine, and the `.config` and the board TOML follow it.

## Klipper or Kalico with Katapult

With Katapult ticked beside Klipper or Kalico, WebFlash configures both on one page. The lead reads "Match your board; options both use are set once.", and the options are split into three groups:

![The Configure step for an STM32G0B1 with Klipper and Katapult: "Board · used by both" with the chip, clock and interface, "Klipper only" with the bootloader offset shown as "8KiB bootloader · set by Katapult", and "Katapult only"](../../assets/webflash/site-configure-pair.webp)

- **Board · used by both**: the options both projects define alike, such as the architecture, the processor model, the clock reference, the communication interface, the CAN bus pins and speed, and the USB ids. You set each one once; WebFlash sets it in both projects.
- **Klipper only** (or **Kalico only**): the firmware's own options, such as its optional features and the pins it sets at startup.
- **Katapult only**: Katapult's own options, such as its **Application start offset**, how to enter it (double-click of reset, a button), its status LED, and whether to build a deployer.

A few options have the same name in both projects but mean different things, and are never shared: the low-level options switch, the pins set at startup, the USB device id (Klipper's and Katapult's differ on purpose), the application address, and the bootloader offset choices.

### When one project refuses a value

Sometimes a shared option has a value one project does not offer. Then WebFlash sets what it can and says so under the option, for example "Katapult has no Serial (on USART5 PD2/PD3)." or "Katapult does not offer … for this chip." The firmware keeps your choice; Katapult keeps its own value for that option.

A firmware in USB to CAN bridge mode is one case WebFlash handles by itself: Katapult has no bridge mode on STM32, so it runs as plain USB on the same pins, and you flash the firmware through Katapult over USB.

### The bootloader offset

Klipper's **Bootloader offset** says where Klipper starts in flash, and that is where Katapult starts the application. So with Katapult beside it, WebFlash sets Klipper's offset from Katapult's **Application start offset** and locks it: the line shows the value and who sets it, "8KiB bootloader · set by Katapult". To change it, change Katapult's application start offset. On an STM32 the two follow each other one for one (Katapult's "8KiB offset" sets Klipper's "8KiB bootloader"); on an RP2040, RP2350 or LPC176x Katapult always starts the application at 16 KiB.

When Klipper has no offset to match, the locked line says so, for example "Klipper has no 4KiB bootloader for this chip. Pick another application offset in Katapult."

### Options only Katapult uses

A shared option can matter to one project only. On an RP2040 behind Katapult, Klipper has no stage-2 bootloader of its own, so its **Flash chip** option is hidden and only Katapult's counts. WebFlash then lists **Flash chip** under **Katapult only**.

![The Configure step for an RP2040 with Klipper and Katapult: "Flash chip" listed under "Katapult only"](../../assets/webflash/site-configure-rp2040.webp)

!!! note "RP2040 boards with an IS25LP flash chip"
    Klipper's default flash chip setting is for the W25Q080 most RP2040 boards carry. A board with an IS25LP chip, such as the KUSBA, flashes and verifies with it but does not boot. Set **Flash chip** to **GENERIC_03H with CLKDIV 4** (under the low-level options): under **Katapult only** with Katapult, or in Klipper's own options without it.

## Switching project or version

You can change the project or version on [page 1](firmware.md) (or in [Embed options](embed.md)) after you have started configuring. WebFlash loads the new version and carries your configuration over: everything you set, plus the selected architecture and processor where you left them at their defaults (the projects default to different chips). A fresh firmware configuration gets the low-level options turned on.

A notice above the options says what happened, for example "Carried the configuration from Klipper master to Kalico main", with what did not come across:

- "Not in this version, so dropped: …": options the new version does not have.
- "Not applied here: … (now off).": values the new version would not take, with what it has instead.
- "Embed options this version lacks: …": options you exposed for the reader that the new version does not have.

**Dismiss** hides the notice.

## Undo, Redo and Reset

**Undo** (↶, Ctrl+Z) and **Redo** (↷, Ctrl+Y or Ctrl+Shift+Z) step through every change to the board: options here, the picks on page 1, and what you set in Embed options. An undo that changes the configuration loads it back into the engine. In a text field, Ctrl+Z is the field's own. Neither works while a build runs.

**Reset** puts every option back to its default, except the microcontroller (the architecture and the processor model) and, for a firmware, the low-level options switch. That is on purpose: Klipper's own default chip is an Atmega AVR, which WebFlash cannot build, and Katapult's is an LPC176x. With Katapult, Reset resets both projects as one undo step.

## Before the configuration loads

The options appear once the version's sources have loaded. While they load, a box above the options shows the progress. If the load fails, the box shows why, with **Try again**.

If you reach Configure some other way than page 1's **Next** (the step bar, a setup's **Edit** in Embed options, the browser's Forward button) before anything has loaded, the box says what loading downloads and its size, offers **Download the compiler while I configure** (ticked), and waits for **Load the configuration**.

## Setups

A board TOML can hold several setups for one board: CAN with Katapult and USB without, for example. When it does, a **Setup** select appears above the options. Picking a setup loads its configurations (with or without Katapult, as that setup has it), and Configure then edits that setup. Setups are added, named and ordered in [Embed options](embed.md); the reader of a card picks one of them.

## Load .config

**Load .config** in the bar above the options replaces the configuration being edited with a `.config` or defconfig: paste it, or **Open a file…**, then **Apply**. What the file leaves out takes its default. With Katapult beside the firmware, **Load into** picks which project it goes into.

A file loaded into one project of a pair also sets the shared options in the other: a Katapult `.config` loaded into Katapult keeps its clock, interface and pins, and Klipper follows them.

Lines that are not `.config` lines (`CONFIG_NAME=value` or `# CONFIG_NAME is not set`) are refused, listed by line number. Options the version does not have are listed afterwards in the notice ("Not in Klipper master, so dropped: …").

To see or download the configuration as text, use the **.config** tab on the [Embed](embed.md) step: the full `.config`, or the minimal defconfig a board TOML holds, for either project.

## Open .config

**Open .config** in the top bar (and **Open a .config** on page 1) starts a new board from a Klipper, Kalico or Katapult `.config` or defconfig. Pick one file, or two to set up a firmware with Katapult beside it (Katapult then ticked). The new board uses page 1's versions, and the site goes to Configure.

WebFlash tells the files apart by what they set:

- Symbols only Katapult has (such as `CONFIG_KATAPULT_VERSION`, `CONFIG_LAUNCH_APP_ADDRESS` or `CONFIG_STM32_APP_START_2000`) make it Katapult's.
- Symbols only Klipper and Kalico have (`CONFIG_WANT_*`, `CONFIG_HAVE_GPIO*`, the architectures Katapult has no port for) make it a firmware's. Klipper and Kalico define the same symbols, so the file's name decides between them when it says (`kalico`, `klipper`), else page 1's pick.

A full `.config` always tells. A short defconfig may not, and then WebFlash asks:

- One file: "Which firmware is this .config for?", with **Klipper**, **Kalico** and **Katapult**. A file whose name says (`katapult`, `canboot`, `deployer`, `klipper`, `kalico`) has that answer preselected, but you still answer.
- Two files: "Which is Katapult's?", with each file's name and **Neither**; the other file is the firmware's, and "Klipper or Kalico?" follows unless its name says.

More than two files, or two of the same project, are refused with a sentence saying so.

The notice after the load ("Opened the .config with Klipper master") lists what did not come across. A `.config` also holds values the Kconfig worked out (the MCU's name, its clock), so the notice lists as not applied only options you can set, and as dropped only what the file actually set. With two files, the options the two set differently are listed as "Klipper's .config won over the file's: …", since the firmware's file decides the shared options.

The board is new, with nothing saved yet: **Save TOML** on the Embed step writes it as a board TOML.

## What WebFlash can build

WebFlash builds firmware for Arm chips only: STM32, RP2040 and RP2350, LPC176x, SAM and SAMD, and HC32F460. You can configure any architecture the project offers, but Atmega AVR, Beaglebone PRU, Allwinner AR100, Linux process and Host simulator configurations cannot be built. The Build step then says, for example, "Atmega AVR firmware cannot be built in WebFlash: it builds for Arm chips only (STM32, RP2040/RP2350, LPC176x, SAM/SAMD, HC32F460)". Build such firmware with the project's own `make`.

See [Chips, methods and browsers](../reference/support.md) for what each chip can be flashed with.
