By default, *tnz* will emulate a 3270 terminal that has 8 colors and `zti` will assume a host terminal capable of true color is being used and use a _tnz-defined color palette_ to display those 8 terminal colors.

If you do not want (or cannot use, in the case of `Terminal.app`) this default color behavior, you can use the `TNZ_COLORS` environment variable. Use `export TNZ_COLORS=256` to direct `zti` to use the 256-color palette instead of true color. Set to an integer less than 16 and `zti` will assume only the _standard_ ansi colors can be used (for example `export TNZ_COLORS=8`). This can be helpful if your terminal doesn't support true color or if you want to change the colors to your liking - terminal emulators typically allow you to set the ansi colors. Set to an integer less than 8 and tnz will emulate a 3270 terminal that has no color capability and `zti` will not use any color capability.

The following table describes, for each color mode, the host terminal colors used for the 8 different 3270 colors.
If different colors are desired, check the zti-hosting terminal for the capability to change the color palette.
You may need to use TNZ_COLORS=8 to get zti to use the customized color palette.

| 3270 Color    | True Color                                                                | 256-Color                                                             | 8-Color                                                                     |
| ------------- | ------------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| black         | `#000000`![#000000](https://via.placeholder.com/15/000000/000000?text=+)  | `016`![#000000](https://via.placeholder.com/15/000000/000000?text=+)  | `0`![#000000](https://via.placeholder.com/15/000000/000000?text=+) Black    |
| red           | `#f01818`![#f01818](https://via.placeholder.com/15/f01818/000000?text=+)  | `196`![#ff0000](https://via.placeholder.com/15/ff0000/000000?text=+)  | `1`![#aa0000](https://via.placeholder.com/15/aa0000/000000?text=+) Red      |
| green         | `#24d830`![#24d830](https://via.placeholder.com/15/24d830/000000?text=+)  | `077`![#5fd75f](https://via.placeholder.com/15/5fd75f/000000?text=+)  | `2`![#00aa00](https://via.placeholder.com/15/00aa00/000000?text=+) Green    |
| yellow        | `#ffff00`![#ffff00](https://via.placeholder.com/15/ffff00/000000?text=+)  | `226`![#ffff00](https://via.placeholder.com/15/ffff00/000000?text=+)  | `3`![#aa5500](https://via.placeholder.com/15/aa5500/000000?text=+) Yellow   |
| blue          | `#7890f0`![#7890f0](https://via.placeholder.com/15/7890f0/000000?text=+)  | `111`![#87afff](https://via.placeholder.com/15/87afff/000000?text=+)  | `4`![#0000aa](https://via.placeholder.com/15/0000aa/000000?text=+) Blue     |
| pink          | `#ff00ff`![#ff00ff](https://via.placeholder.com/15/ff00ff/000000?text=+)  | `201`![#ff00ff](https://via.placeholder.com/15/ff00ff/000000?text=+)  | `5`![#aa00aa](https://via.placeholder.com/15/aa00aa/000000?text=+) Magenta  |
| turquoise     | `#58f0f0`![#58f0f0](https://via.placeholder.com/15/58f0f0/000000?text=+)  | `123`![#87ffff](https://via.placeholder.com/15/87ffff/000000?text=+)  | `6`![#00aaaa](https://via.placeholder.com/15/00aaaa/000000?text=+) Cyan     |
| white         | `#ffffff`![#ffffff](https://via.placeholder.com/15/ffffff/000000?text=+)  | `231`![#ffffff](https://via.placeholder.com/15/ffffff/000000?text=+)  | `7`![#aaaaaa](https://via.placeholder.com/15/aaaaaa/000000?text=+) White    |

**The actual terminal 8-bit color palette may not match the table above. It is common for terminal emulators to customize the palette.**