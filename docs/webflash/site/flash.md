---
description: "The site's Flash step: what it offers to flash, the Method select, the steps for each method, the write list, the confirmation, the progress, the printer.cfg hint, and Upload firmware."
---
# Flash

The Flash step writes the firmware to the board from the browser. It takes the build you made, or a file you have, offers the flashing methods that fit it, tells you how to put the board in the right mode, and then writes, reads back and verifies the flash. At the end it gives you the lines for `printer.cfg`.

This page is about the step's controls. What each method needs, the drivers per operating system and how to get a board into its bootloader are on [Flashing methods](../flashing.md); what to do when a step fails is on [Troubleshooting](../troubleshooting.md).

![The Flash step for Katapult and Klipper built together: the Method select on "DFU (STM32 ROM) · flashes both at once", the reason under it, the list of what gets written with Katapult at 0x08000000 and Klipper at 0x08002000, the numbered steps and the Connect button](../../assets/webflash/site-flash-pair.webp)

Flashing needs Chrome or Edge on a computer: they have WebUSB and Web Serial, which the methods use to talk to the board. Brave runs every method but the UF2 drive unless you turn its File System Access flag on. Firefox and Safari have neither API, so there the step offers the downloads only; see [Troubleshooting](../troubleshooting.md#firefox-and-safari).

## What the step offers

The line at the top of the card names the firmware the step would write: its name, its address range, the micro-controller and version when known, and where it came from (**from this build**, **uploaded** or **the board TOML's prebuilt file**). It comes from one of these, in this order:

- **A file you uploaded**, with **Upload firmware** in the top bar or **Flash a file you have** on page 1. It has a **Forget** button beside it. A build that finishes after the upload takes its place; uploading the file again brings it back. See [Upload firmware](#upload-firmware).
- **A `[prebuilt]` board TOML's own file**, when the TOML was opened together with it. Such a TOML always flashes its own file, never a build. Without the file the card says so: "This board TOML flashes `<file>`, which was not opened with it: open the TOML again together with `<file>`, or use Upload firmware."
- **The Build step's output**, while it still matches the configuration: the same project, version and `.config` for every part that was built. With Katapult ticked, Katapult's build and the firmware's build both have to match, and they go to the board as one firmware (see [Klipper and Katapult together](#klipper-and-katapult-together)). Change an option after building and the build is no longer offered: the [Build step](build.md) shows **Rebuild**. Opening a board TOML clears the builds.

With none of them, the card says "Build first, or use **Upload firmware** to flash a file you have."

## The Method select

The **Method** select lists the ways this firmware can be written, best first. The step starts on the first one this browser can run, and keeps the one you pick while the list still holds it. The names in the select and the ids a board TOML uses for them:

| In the select | Id | Writes through |
|---|---|---|
| **Katapult (USB or UART)** | `katapult` | Web Serial |
| **Katapult over CAN** | `katapult-can` | WebUSB, to a USB to CAN adapter |
| **DFU (STM32 ROM)** | `dfu` | WebUSB |
| **PICOBOOT (RP2 BOOTSEL)** | `picoboot` | WebUSB |
| **UF2 drive (RP2 BOOTSEL)** | `uf2` | the File System Access API |
| **Download the files** | `download` | nothing: you save the files |

The list comes from the configuration: the chip, the communication interface and whether the firmware starts after a bootloader. A Klipper build with a bootloader offset gets Katapult first (over CAN for a CAN build), then the chip's ROM method (DFU on an STM32 whose ROM has USB DFU, PICOBOOT and the UF2 drive on an RP2040 or RP2350), then **Download the files**. [Flashing methods](../flashing.md#how-the-methods-are-picked) has the whole rule.

The line under the select says why the method is offered, such as "Why Katapult: the firmware starts at 0x08002000, after a bootloader, so Katapult updates it over USB."

The board TOML can narrow and order the list: `[flash] methods`, or a setup's own `methods`, keeps only the methods it names, in its order. A method it names that does not fit the configuration is left out, with a warning under the reason line: "The board TOML's "dfu" does not fit this configuration, so it is left out." See [`[flash]`](../reference/board-toml.md#flash) in the board TOML reference.

A method this browser cannot run stays in the list with **(not here)** after its name. Picking it shows why, for example "**DFU** needs WebUSB, which this browser does not have (Chrome or Edge do): download the files and flash them with Chrome or Edge, or your usual tools.", and offers the downloads instead.

## The steps

Under the write list, the step tells you how to get the board ready, as short numbered steps for the method. For DFU they read:

1. Plug the board in over USB.
2. Hold BOOT0, tap RESET, release BOOT0.
3. Click **Connect** and pick "DFU in FS Mode".

A board TOML can replace them with its own text for each method, in `[flash.instructions]`, keyed by the method's id. That text uses the board TOML's markup (`**bold**`, `` `code` ``, `[links](https://example.org)`, a blank line between paragraphs), so a board's page can name its own buttons: "Hold BOOT, tap RESET, release BOOT, then click Connect."

The default steps for each method are on [Flashing methods](../flashing.md).

## Connect

The buttons under the steps depend on the method:

| Method | Buttons |
|---|---|
| Katapult over USB | **Connect** (the browser lists Katapult ports only), **Any serial port** (every port, for a USB-UART adapter), **Restart Klipper into Katapult** |
| Katapult over UART (a firmware whose interface is serial) | **Connect** (every serial port, since an adapter has no Katapult id), **Restart Klipper into Katapult** |
| Katapult over CAN | **Connect** (the browser lists USB to CAN adapters) |
| DFU, PICOBOOT | **Connect**, and **Restart Klipper into the bootloader** for a firmware whose Klipper runs a USB serial port |
| UF2 drive | **Pick the drive**, **Download .uf2** |
| Download the files | a **Download** button for each file |

**Connect** opens the browser's own device picker, which lists only the devices the method can use. Pick the board (or the adapter) and click **Connect** in the picker. The browser then remembers that this site may use that device, which lets the restart from Klipper below find the bootloader by itself next time.

<!-- screenshot: Chrome's USB device picker listing "DFU in FS Mode" for the site -->

Right after the pick, the step opens the device and claims it, so a missing driver or a device another program holds shows up now rather than after you click Flash. A UF2 drive is read for its `INFO_UF2.TXT`, so the confirmation can name the board the drive belongs to, and a folder that is no BOOTSEL drive is refused here.

**Restart Klipper into Katapult** and **Restart Klipper into the bootloader** are for a board that runs Klipper right now. Pick Klipper's port in the picker; WebFlash asks Klipper to restart into its bootloader. Over a USB-UART adapter that is Klipper's serial bootloader request, and Katapult then answers on the same port, so the step goes straight on to the confirmation. On a USB port it is the 1200-baud touch, after which the board comes back as another USB device: the step waits up to 10 seconds for it, counting down, but the browser can only find it by itself when this site was allowed to use that device before. Otherwise the step asks you to pick it: "The board restarted as the Katapult port: pick it in the browser's list.", with a **Pick the Katapult port** button.

The log records each step ("Connected: …"); open **Log** at the bottom of the card to read it, and **Copy** to copy it.

## What gets written

Above the steps, a list says what the method writes: one row per part, with its name, its address and its size. For a single build it is one row, named after the project ("Klipper"); for an uploaded file, after the file. While the flash runs, the row being written spins and the rows already written get a check mark. When a flash fails, the row it failed in gets a cross, until you start again.

## Klipper and Katapult together

When page 1 has Katapult ticked beside Klipper or Kalico, the two builds go to the board as one firmware: Katapult at its flash start and the firmware at its application address, two rows in the write list. The step refuses the pair when Katapult runs past the firmware's address, with a sentence saying which offset to change.

The Method select then has two kinds of methods:

- **The chip's ROM methods write both at once.** DFU, PICOBOOT and the UF2 drive say **· flashes both at once** after their names, and write Katapult and Klipper in one session. Use one of these the first time, when Katapult is not on the board yet. The UF2 drive gets one `.uf2` made from both parts.
- **Katapult's own methods write the firmware alone.** **Katapult (USB or UART) · Klipper only** and **Katapult over CAN · Klipper only** (with the firmware's name) write only the firmware, onto the Katapult already on the board: the write list starts with a "Katapult · already on the board" row, and a notice says how to put Katapult there first: "Katapult has to be on the board already: flash it once with DFU." Use these for later updates.

![The Flash step on "Katapult (USB or UART) · Klipper only": the notice that Katapult has to be on the board already, the write list with Katapult marked as already on the board and Klipper as the one row to write, and the Connect and Restart Klipper into Katapult buttons](../../assets/webflash/site-flash-katapult.webp)

A chip whose ROM has no method WebFlash runs, such as the LPC176x, has no "flashes both at once" method. There the notice says to copy `deployer.bin` to the SD card as `firmware.bin` and power the board up once (when the Katapult build made a `deployer.bin`), or else to write `katapult.bin` with an SWD or ISP tool, and **Download the files** lists the same steps. See [Klipper and Katapult together](../flashing.md#klipper-and-katapult-together).

## Confirm and flash

Once the device is connected, the step shows what it is about to do: the device as the browser names it and the micro-controller the firmware was built for; hover it for the address range and the size. "Nothing is written until you click Flash; it is read back afterwards." (on the UF2 drive: "The board restarts by itself once the file is on the drive.").

Click the button that names what goes to the board, **Flash Katapult and Klipper** or **Flash Klipper**, to start, or **Cancel** to release the device. The site always asks. A card on a docs page asks too, unless its theme sets `confirm_flash = false`; see [`[behavior]`](../reference/themes.md#behavior) in Themes.

For Katapult over CAN, the list of nodes comes after **Flash**, once the adapter is up and the bus was asked who is there: "1 node answered on the bus; pick the one to flash:". A node running Klipper says it will be restarted into Katapult. Pick the node and click **Use this node**. A node that a running Klipper host holds does not answer; open **Node not listed? Enter its canbus_uuid**, type the UUID from `printer.cfg` (12 hex digits; spaces, colons and dashes are fine) and click **Use this UUID**. See [Katapult over CAN](../flashing.md#katapult-over-can).

![The CAN node list after Flash: two nodes that answered on the bus, one in Katapult and one running Klipper with the note that it will be restarted into Katapult, the Use this node and Cancel buttons, and the folded "Node not listed? Enter its canbus_uuid" field under it](../../assets/webflash/site-flash-can.webp)

## Progress

A line and a bar show each phase: the erase counts pages (DFU) or sectors (PICOBOOT), the write counts bytes, and the read-back counts bytes or, for Katapult, blocks. For example "Erasing: 35% (8 of 23 pages)", "Writing: 42% (19.2 KiB of 45.8 KiB)", "Verifying: 100% (26 of 26 blocks)". The UF2 drive is written and then read by the board itself, so it shows the write alone.

While a device is being picked or written:

- The **Method** select is grayed out, and the connect buttons give way to "Waiting for the device…" or "Flashing…".
- A change elsewhere, such as an option in Configure, does not interrupt the flash. The new firmware waits until the flash ends, and the result of the flash stays on the card; the device is then released, and you connect again to flash the new one.
- Uploading a raw `.bin` is refused ("A flash is running; upload the file again once it has ended.").

There is no Stop button once a flash has started: **Cancel** in the confirmation is the last point to back out. If the board is unplugged during the write, the step fails with "The device went away". A board cut off this way can still be flashed: the chip's ROM bootloader cannot be overwritten, and Katapult's own methods never write over Katapult, so put the board back in its bootloader, connect again and flash again.

## The result

A flash that worked says **✓ Flashed and verified.**, names the bootloader that took it (such as "Katapult v0.0.1-115-g3b973a4 on … (stm32g0b1xx)") and "The board has restarted." On the UF2 drive it says **✓ The board took the file and restarted.**, or **✓ The .uf2 was written.** with "Eject the drive if it is still there in a few seconds.", since the drive cannot be read back.

![A finished flash: "Flashed and verified" with the device, and under "Add this to printer.cfg:" an [mcu] section with a serial line and a comment on how to find the serial, with a Copy button](../../assets/webflash/site-flash-done.webp)

Under it, **Add this to printer.cfg:** gives the `[mcu]` section for the firmware, with **Copy**. Its form follows the firmware's interface, not the method it was flashed with:

- **USB**: `serial: /dev/serial/by-id/usb-Klipper_<mcu>_<serial>-if00`. The page cannot know Klipper's serial: Web Serial gives none, and the serial numbers of the ST ROM and the RP2040's BOOTSEL ROM are not the chip id Klipper reports. A comment says how to find it: `ls /dev/serial/by-id/` on the host, once Klipper runs.
- **CAN, and a USB to CAN bridge**: `canbus_uuid: <uuid>`, with the UUID of the node that was flashed when it came from the bus, else a placeholder and a comment naming `canbus_query.py`.
- **UART**: `serial: /dev/serial/by-id/<the USB-UART adapter>`, with `baud:` when the firmware's `CONFIG_SERIAL_BAUD` is not Klipper's default, 250000.

A Katapult build gets no hint, since Klipper does not talk to Katapult.

Picking the node of a USB to CAN bridge board itself in the CAN node list restarts the bridge into Katapult on its own USB port: the card says "The bridge is restarting into Katapult. Connect again to finish: the method is now Katapult." and switches the Method select to Katapult. Connect again and flash; the hint then carries the bridge's UUID.

## When something fails

A failed step says what went wrong in a box under the steps, with a title and a sentence, such as "The browser could not claim the device", and "The fixes are under "Trouble connecting?"." The **Trouble connecting?** fold at the bottom then opens with the fixes as a numbered list, written for your operating system and browser: the Zadig steps on Windows, the udev rule or the `dialout` group on Linux, and so on.

![A failed flash: the error box with its title and message, and the Trouble connecting? fold open with numbered fixes](../../assets/webflash/site-flash-error.webp)

Before anything fails, **Trouble connecting?** holds what the method needs (its driver, its permissions) and "Board not listed? Put it in its bootloader again, plugged in directly (not through a hub)." Every title and its fixes are on [Troubleshooting](../troubleshooting.md).

## Upload firmware

**Upload firmware** in the top bar (**Upload** on a narrow screen), and **Flash a file you have** on page 1, open a file and go straight to the Flash step with it, past Configure and Build.

The step reads the format from the file's content, not its name:

- **`.hex`** (Intel HEX), **`.elf`** and **`.uf2`** carry their own addresses.
- **`.bin`**, a raw image, does not: the step asks "`klipper.bin` has no address: where does it go (hex)?", with the usual answers under it (STM32: `0x08000000`, or `0x08002000` after an 8 KiB Katapult; RP2040: `0x10000100`, or `0x10004000` after Katapult). The field starts at the address the configuration or the `[prebuilt]` table gives. Type the address in hex, with or without `0x`, and click **Use this address**.
- **A text file** is refused, for example a `klipper.dict`: "`klipper.dict` is a text file, not a firmware image (a Klipper dictionary, or an Intel HEX file whose first record cannot be read): upload a .bin, .hex, .uf2 or .elf file."

A Klipper or Kalico file carries its dictionary, with the micro-controller it was built for, the pins its interface reserves and the CAN bitrate, and that decides its methods rather than the page's configuration: a CAN build gets Katapult over CAN even while Configure holds a USB configuration, and the reason line says so ("The file was built for CAN bus (PB0,PB1 at 1000000 bit/s), not for USB as this configuration is; the file's own settings decide the methods."). A file without a dictionary uses the configuration's methods when it was built for the same chip, else what its address range or its UF2 family says. A UF2 for another chip family than the RP2040 or RP2350 is offered as a download only.

The log names what was read: "Uploaded klipper.bin: 0x08002000 to 0x0800d72f (45.8 KiB), built for the stm32g0b1xx".

## Download the files

**Download the files**, and every method the browser cannot run, lists the files as buttons with their sizes, the one the step would write first. For a build that is every output (`klipper.bin`, `klipper.elf`, `klipper.uf2`, `klipper.dict`, `.config`, `defconfig`, ...); for Katapult and a firmware together, both builds' files, with Katapult's `.config` and `defconfig` saved as `katapult.config` and `katapult.defconfig`. An RP2040 or RP2350 firmware without a `.uf2` of its own, and a pair, also get a `.uf2` made from the whole image.

## Make an embed

**Make an embed** in the step's footer goes to the [Embed step](embed.md), which turns the board into a card for a docs page. **Back** goes to the step before it: Build, or page 1 for a `[prebuilt]` board TOML, which skips Configure and Build.

!!! note "Trying the step without a board"
    The site can run the Flash step against scripted devices, so every method and its error paths can be tried without hardware: see `?mock=` in [Site URLs and storage](../reference/site.md).
