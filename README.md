# a2600_breakout

PCB that plugs into the cartridge slot of an Atari 2600 and connects the cartridge bus to an STM32F4XX DevEBox development board.

This branch (`stm32-overlay`) reworks the original breakout board. The original board exposed every cartridge line on 0.1" headers. This version routes the cartridge edge straight to a DevEBox mounted on top.

![STM32 overlay](breakout_stm_overlay.png)

## Board

- 2-layer board with the cartridge edge contacts along the bottom edge
- Footprint U1 for the STM32F4XX DevEBox, mounted with its four 3.2 mm mounting holes
- 6 mil tracks and spacing, 0.35 mm vias

### Pin mapping

| Cartridge | DevEBox |
|---|---|
| D0–D7 | PD8–PD15 |
| A0–A12 | PE0–PE12 |
| VDD | 5V |
| GND (both contacts) | GND |

## Files

| File | Contents |
|---|---|
| `breakoutbrd.sch`, `breakoutbrd.brd` | Eagle 9.6.2 schematic and board (XML) |
| `a26board.lbr` | Eagle library with the cartridge edge and DevEBox footprints |
| `jlcpcb_2_layer_v9.cam` | Eagle CAM job that generates JLCPCB Gerbers |
| `breakoutbrd/` | KiCad project from an earlier import |
| `breakout_stm_overlay.png` | Preview of the DevEBox placement |

## Opening in EasyEDA

EasyEDA imports Eagle XML files directly:

- **EasyEDA Pro:** File → Import → EAGLE, then select `breakoutbrd.sch` and `breakoutbrd.brd`, or a zip containing them and `a26board.lbr`.
- **EasyEDA Standard:** File → Open → EAGLE, then open the `.brd` for the board and the `.sch` for the schematic.

Notes:

- For DRC, set the minimum track width and clearance to 6 mil (0.15 mm). Otherwise EasyEDA flags every track.
- The grey lines below the edge contacts are gold-plating stubs on Eagle's `tFinish`/`bFinish` layers. They aren't copper and aren't exported to the Gerbers, so you can ignore them.
- KiCad 10 can also convert the board: `kicad-cli pcb import --format eagle -o breakoutbrd.kicad_pcb breakoutbrd.brd`. It can't convert the schematic.

## Ordering from JLCPCB

Generate Gerbers with `jlcpcb_2_layer_v9.cam` and upload the zip. Change these settings and leave the rest at the defaults:

| Option | Setting | Why |
|---|---|---|
| Base material | FR-4 | |
| Layers | 2 | |
| PCB thickness | 1.6 mm | The edge plugs into the console slot. Measure an original cartridge board at the contacts with calipers and match it. |
| Surface finish | ENIG | Flat gold contacts that don't oxidize. Don't use OSP: inserting the board wipes the coating off and the bare copper corrodes. HASL leaves uneven solder on the contacts. |
| Gold fingers | Optional, with 45° bevel | Thicker hard gold on the contacts. Worth it if you'll insert the board often. The bevel makes insertion easier. |
| Copper weight | 1 oz | |
| Mark on PCB | Specify a location or Remove | Otherwise JLCPCB prints an order number somewhere on the board |

There are no SMT parts, so you don't need PCB assembly. You solder the DevEBox headers yourself.

Shipping: a DDP option (Delivered Duty Paid) includes import duties in the checkout price, so the carrier won't bill you on delivery.

Ordering through JLCPCB's desktop app (JLCONE) can be cheaper than the website because of app-only promotions. Compare the two quotes before ordering.

## Credits

Original breakout board by lodefmode (lodef.mode@gmail.com). Unlicensed / public domain.

Original board photos: [image.jpg](image.jpg), [pic1.jpg](pic1.jpg), [pic2.jpg](pic2.jpg)
