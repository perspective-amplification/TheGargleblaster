# The Gargleblaster
Open Hardware pedal based on the Tonebender 3 knob but, like the Base13, has a true +9v supply and a buffered output.

The operation of a PNP fuzz from a +9v rail can be achieved by AC coupling into an amplifier circuit that is referenced to +9v rather than ground, but this is susceptible to excess noise in the context of a pedal that is likely to be operated with a high gain - not a great scenario. In this case, a -9v rail is created using inverters (MAX1044 or ICL7660S). Given the noisy nature of fuzz circuits, it is generally important for both ground and any rails to be very clean - a 9v battery being ideal but less convenient than a 9v PSU. Accordingly, this design cascades 2 inverters to create a-ve rail of around 16v to 18v which then provides enough headroom to use a -9v regulator for the -9v rail.

## Schematic

![Gargleblaster schematic](assets/Gargleblaster.svg)

The negative supply: ![Negative supply](assets/NegativePSU.svg)

## Repository layout

| Path | Contents |
|------|----------|
| `hardware/` | EasyEDA Pro project (schematic and PCB) |
| `mechanical/` | `Legend.dxf`, the enclosure legend artwork |
| `docs/circuits/` | Source files (`.schematic`) for the documentation schematics |
| `docs/design/` | Design notes |
| `docs/reference/` | Index of third-party documents (the documents themselves are not committed) |
| `assets/` | Exported schematics |

## Licence

Copyright (c) 2026 Oliver Gardiner.

This source describes Open Hardware and is licensed under the CERN-OHL-S v2. You may redistribute and modify it under the terms of the [CERN Open Hardware Licence Version 2 - Strongly Reciprocal](LICENSE).

This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-S v2 for applicable conditions.

Source location: https://github.com/perspective-amplification/TheGargleblaster
