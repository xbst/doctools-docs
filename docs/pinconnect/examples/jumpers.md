---
description: "Compare Atlas and classic pinouts of the same six jumper headers. Trace a group of connectors, change jumper settings, and save a PNG."
hide:
  - toc
---
# Jumper settings

Jumper caps join pairs of pins to select a setting. Try the same six headers in two views. Both examples use the same image, pin assignments and jumper settings.

## All six pinouts in Atlas

Find the three two-row headers along the top of the board. One outline surrounds them and a short line leads to the three cards above them. Select the middle header to zoom in on **Microstepping (A4988)**. Choose **Full** to remove all three caps, then **1/8** to fit two. Drag the diagram up if you need to see the rest of the choices. Press **Fit** to see the whole board again.

![Atlas diagram of six jumper headers with Fan voltage, Microstepping and Data routing grouped in one row](../../pinouts/jumpers/jumpers-atlas.pinout.html){ type=iframe style="min-height:80vh;width:100%" }

Now select **Fan voltage**, the left card in the group, to find its header. Its VFAN pins differ from the MS1, MS2 and MS3 pins in the middle and the data signals on the right. The [diagram](../reference/themes.md#reading-a-diagram) groups headers by their type, orientation, pin count and spacing. Each keeps its own labels and jumper choices.

Change **Fan voltage** to **12V**, then use **Save diagram as PNG** to keep a copy with both changes. The image includes the entire diagram even when you're zoomed in. **Show classic view** lets you inspect one connector at a time.

## Classic view in the default theme

Click or tap a header to pin its tooltip, then choose a setting. Reopening the header restores its starting positions.

![Live pinout of six jumper headers with switchable settings](../../pinouts/jumpers/jumpers.pinout.html){ type=iframe }

## Jumper patterns

The six headers cover the common patterns, from simplest to most involved.

| Header | Shape |
|---|---|
| CAN termination | An on/off jumper: one setting fits it, the other leaves it open. |
| Boot mode | A selector with a shared middle pin: the two positions overlap on one pin. |
| Fan voltage | An N-way selector: one row is shared, and one jumper picks a pin in the other. |
| Microstepping (A4988) | Combinations: each setting lists every jumper it fits, or none at all. |
| Data routing | A multi-pole switch: two jumpers that always move together. |
| Config header | Groups: unrelated jumpers on one header, each chosen on its own. |

The [board TOML reference](../reference/board-toml.md#connectorsetting) explains how to write each one, and [the designer](../designer.md) has an editor for them.

## The source

Download [the Atlas config](../../pinouts/jumpers/jumpers-atlas.toml) or [the classic config](../../pinouts/jumpers/jumpers.toml) and the shared [board image](../../pinouts/jumpers/jumpers.png). Open both files in the [designer](https://pinconnect.isiks.tech). The only change to the board data is `theme = "atlas"` in `[board]`.

??? example "The fan voltage selector in `jumpers.toml`"

    ```toml
    --8<-- "docs/pinouts/jumpers/jumpers.toml:78:127"
    ```
