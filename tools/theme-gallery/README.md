# Theme gallery

Regenerates the 14 screenshots in [the themes reference](../../docs/pinconnect/reference/themes.md). Each of the seven bundled themes gets a light and a dark image in `docs/assets/pinconnect/theme-<name>-{light,dark}.webp`.

The script runs `pinconnect` on the same board for each theme and opens the result in Chrome. For `atlas`, it hovers over a connector to highlight its hotspot and card while keeping the entire diagram in view. For `default`, `slate`, `ocean`, `terminal`, `midnight`, and `workbench`, it opens the classic list and pins the same connector. The full-page `ocean` capture includes the list below the board.

Run from the repository root after a theme or renderer change that affects appearance:

```bash
python tools/theme-gallery/generate.py            # uses the maintainer's sample board
python tools/theme-gallery/generate.py BOARD.toml BOARD.png   # your own board
```

The default board lives outside the repo, so a contributor should pass their own board TOML and image. It needs a connector with id `FS1` to pin; change `PIN_ID` in `generate.py` if your board names things differently.

Install PinConnect, Playwright and Pillow as described in the [generator setup](../README.md). Playwright uses the system Chrome and needs network access for Google Fonts. The script saves 1600-pixel-wide WebP files. Compare decoded pixels with the previous images and commit only new or visibly changed captures.
