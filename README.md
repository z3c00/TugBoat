# TugBoat

A compact filament feeder with one module per spool. Each module has a Sherpa Mini extruder, a round NEMA14 motor, a BTT EBB36 CAN board, a telescoping buffer and a filament switch for runout and autoload.

![TugBoat](images/B12b_hero.png)

## Features
- **Size:** about 56.4 × 119.1 × 48 mm per module.
- **Buffer:** a slide telescopes over a fixed PTFE tube and runs in a V guide, with only a very light assist spring. Two D2F-L switches trip 2.5 mm before the stops: 30 mm stroke, 25 mm between triggers.
- **Filament switch:** sits in the inlet, just before the Sherpa gears, and handles both runout and autoload.
- **Extruder mount:** the Sherpa Mini mounts directly on the housing, which replaces the stock rear housing. The motor sits in a pocket in the back.
- **Lid:** held by magnets and 2 locating pins, with no screws. The name is engraved and the boat icon is a light window for the status LED (WS2812B).
- **Wiring:** all wires are hidden in channels. One CAN cable per module, daisy-chained.
- **Printing:** all parts print in ABS without supports.

| Front | Side | Back | Status LED |
|---|---|---|---|
| ![](images/B12b_front.png) | ![](images/B12b_side.png) | ![](images/B12b_back.png) | ![](images/status_led_on.png) |

## Variants
| Folder | Plate | Notes |
|---|---|---|
| [`B12b_short_plate`](B12b_short_plate) | The plate and back cover end under the motor | Lighter (~105 cm³) |
| [`B12_long_plate`](B12_long_plate) | The plate and back cover run full width to the bottom | ~108 cm³ |

Each folder contains:
- `STL/`: the printed parts. The number at the end of each file name is the quantity for one module.
- 3MF files for the multicolor lid.
- A STEP of the assembly, without the Sherpa Mini.
- `BOM.md`: the bill of materials, print settings, assembly steps and Klipper notes.

![Long plate](images/B12_hero.png)

## What you need (per module)
- Sherpa Mini extruder kit (Annex Engineering). Print its housing_core, housing_front and idler_arm_long; the rear housing is not needed.
- A round 36 mm NEMA14 motor with a 10T pinion.
- A BTT EBB36 CAN board.
- 3 D2F-L microswitches, 2 Bondtech ECAS04 couplings, 8 magnets (6 × 3 mm), M3 heat inserts and screws.

The full list is in each variant's `BOM.md`.

## Status
This is a prototype: first test prints are in progress, so check the fits with the test coupons first. Mounting on the printer is not designed yet.

## License
[GPL-3.0](LICENSE). Sherpa Mini is a product of Annex Engineering, and its parts are not included here.

Design by z3c0.
