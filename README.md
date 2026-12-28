# ESP32-S3 WLED UnderGlow Hat

An input and output board for WLED car lighting. It stacks under an [ESP32-S3 D1 Pico](https://github.com/rhkean/kicad_ESP32-S3_D1_Pico) and adds eight LED data outputs, CAN bus, stereo audio input, a dome light input and two switched 12 V outputs. Made for a 2024 Toyota GR86. Designed in KiCad for assembly by JLCPCB.

**Status:** redesigned in December 2026. The design checks are clean, but this version has not been built or tested. See [before ordering](#before-ordering).

## Specifications

| | |
|---|---|
| LED outputs | 8 data lines, 5 V level (74LV1T125 buffers), each with its own ground pin |
| CAN | TCAN3403-Q1 transceiver, using the ESP32-S3's built-in CAN controller |
| Audio | ES7241D stereo converter, I2S |
| Dome input | One wire, active when grounded |
| Interior light output | Switched 12 V, up to 1.5 A |
| Relay output | Switched 12 V for a relay coil, limited to about 0.26 A |
| Power input | Vehicle 12 V, for the two switched outputs only |
| Size | About 31 x 30 mm, 6 layers, all components on top |

**The Hat does not power the Pico.** The Pico needs its own 5 V supply, and the Hat takes its 3.3 V and 5 V from the Pico.

## Connectors

Both are side-entry, 2-row JST ZPD connectors with a 1.5 mm pitch. The design allows 1 A per pin.

### CN301: outputs (SM18B-ZPDSS-TF, mates with ZPDR-18V-S)

| Pin | Signal | | Pin | Signal |
|---|---|---|---|---|
| 1 | Relay coil + (relay pin 86) | | 2 | Relay coil return, GND0 (relay pin 85) |
| 3 | LED 8 data | | 4 | GND |
| 5 | LED 7 data | | 6 | GND |
| 7 | LED 6 data | | 8 | GND |
| 9 | LED 5 data | | 10 | GND |
| 11 | LED 4 data | | 12 | GND |
| 13 | LED 3 data | | 14 | GND |
| 15 | LED 2 data | | 16 | GND |
| 17 | LED 1 data | | 18 | GND |

### CN302: inputs and interior light (SM14B-ZPDSS-TF, mates with ZPDR-14V-S)

| Pin | Signal | | Pin | Signal |
|---|---|---|---|---|
| 1 | Audio right | | 2 | Audio ground |
| 3 | Audio left | | 4 | Audio ground |
| 5 | CAN N (CAN low) | | 6 | GND |
| 7 | CAN P (CAN high) | | 8 | Dome input |
| 9 | Interior light +12 V out | | 10 | GND |
| 11 | Battery +12 V in | | 12 | GND |
| 13 | Battery +12 V in | | 14 | GND |

- **Audio level:** designed for a 2.2 Vpp (0.78 Vrms) RCA line-level source. Up to about 4.6 Vpp (1.6 Vrms) should also work, but is not tested; louder signals clip. **Do not connect speaker outputs.**
- **Audio ground:** connect it only to the audio source, not to the car's ground. It joins the main ground at a single point on the board (NT801).
- **Relay return:** wire it to pin 2, not to another ground. See [GND0](#gnd0).

## GPIO settings

These numbers are for a Pico **v2.0**.

| Function | GPIO | Header pin | Notes |
|---|---|---|---|
| LED 1 | 2 | 13 | Also drives the Pico's activity LED |
| LED 2 | 46 | 21 | Strapping pin, pulled down on the Pico |
| LED 3 | 43 | 23 | Serial output (TX) while the ESP32 starts |
| LED 4 | 41 | 34 | |
| LED 5 | 40 | 24 | |
| LED 6 | 39 | 35 | |
| LED 7 | 38 | 25 | |
| LED 8 | 47 | 36 | |
| I2S data (SD) | 1 | 15 | |
| I2S word select (WS) | 7 | 17 | |
| I2S bit clock (SCK) | 3 | 16 | |
| I2S master clock (MCLK) | 4 | 14 | |
| CAN TX | 16 | 39 | |
| CAN RX | 15 | 40 | |
| CAN standby | 8 | 30 | Drives the TCAN3403 STB pin; high is standby |
| Dome input | 5 | 20 | Active low |
| Relay enable | 18 | 38 | High is on |
| Interior light enable | 17 | 29 | High is on |
| Fault | 21 | 37 | Active low, shared by both 12 V switches |

- **LED 3** may flicker when the ESP32 starts, because it sends start-up messages on GPIO 43.
- **Fault** can go low briefly while the engine is being started. Firmware should not turn the relay off for a short fault.
- **Left free:** the fast SPI pins (GPIO 9-14), and GPIO 0, 6, 42, 44, 45 and 48.
- **Pico v1.0:** set I2S data to GPIO 9, bit clock to GPIO 11 and word select to GPIO 13. The other numbers are the same.

## Use on a QuinLED Dig-Uno V4

The Hat and Pico can stack on a Dig-Uno V4, but some header pins also connect to parts of the V4. The schematic marks these with `V4:` labels next to the header.

- **LED 1** uses the V4's button pin. Do not wire a button to it.
- The V4's **Q1 and Q2** pins are used by the Hat's 12 V outputs: Q1 for the interior light and Q2 for the relay.
- The V4's **Q3 and Q4** pins are shared with two LED outputs. If you need Q3, the Hat's LED 6 cannot be used. If you need Q4, LED 4 cannot be used.
- Check that the V4's terminal block fits under the Hat before stacking.

This combination has not been tested.

## Design notes

### Layers

| Layer | Use |
|---|---|
| 1 (top) | Components, traces and 12 V |
| 2 | Ground |
| 3 | 3.3 V, with a 5 V area under the LED buffers |
| 4 | Ground |
| 5 | Traces |
| 6 (bottom) | Ground |

### Grounds

- **GND:** main ground.
- <a id="gnd0"></a>**GND0:** relay return only. It runs on its own copper to header pin 31 and is intentionally not connected to GND on the Hat or the Pico. The board below, or your wiring, must connect pin 31 to ground, or the relay will not work.
- **GND2:** local ground for the two 12 V switches. It connects to GND through R914 and D912, which protect the switches if the battery is connected backwards.
- **GND3:** audio ground, joined to GND at NT801.

### Relay current limit

R925 and R926 (26.1k each, in series) set the limit to about 0.26 A. This suits a coil of about 80 ohms, which draws about 0.18 A at 14 V. D901 and D922 share the relay current, because each is rated for 0.2 A.

## Before ordering

- [ ] Regenerate the production files. The ones in `jlcpcb/production_files/` are from June 2026 and are for the **old design**.
- [ ] Select vias that are **filled and capped** (epoxy filled, plated over). The board has many vias in component pads, and unfilled vias there can draw solder away from the joints.
- [ ] Order as 6 layers.

## To verify on the first board

- [ ] Temperature of the interior light output at 1.5 A
- [ ] Relay switching with the real relay, including while the engine is being started
- [ ] CAN reception in the car
- [ ] Audio input noise

## Files

| Path | Contents |
|---|---|
| `ESP32-S3_WLED_UnderGlow_Hat.kicad_pro` | KiCad project; open this one |
| `ESP32-S3_WLED_UnderGlow_Hat.kicad_sch` | Top sheet |
| `IO_Board.kicad_sch` | Header and connectors |
| `WLED_Outputs.kicad_sch` | LED buffers and 12 V switches |
| `CANBus_Interface.kicad_sch` | CAN transceiver |
| `GR86_Inputs.kicad_sch` | Audio input |
| `Dome_Input.kicad_sch` | Dome light input |
| `ESP32-S3_WLED_UnderGlow_Hat.kicad_dru` | Design rules; needed for a correct rule check |
| `jlcpcb/production_files/` | Gerbers, BOM and placement file for JLCPCB (old design) |

## License

Copyright (c) 2026 Robert Kean

This source describes Open Hardware and is licensed under the CERN Open Hardware Licence Version 2 - Weakly Reciprocal (CERN-OHL-W v2). You may use, modify and distribute it, and make products from it, under the terms of that licence. See [LICENSE](LICENSE) for the full text.

This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. See the licence for the applicable conditions.

SPDX-License-Identifier: `CERN-OHL-W-2.0`

Source location: <https://github.com/rhkean/kicad_ESP32-S3_WLED_UnderGlow_Hat>

This project is not affiliated with or endorsed by Toyota, QuinLED, WLED or Espressif Systems. Their names are used only to identify compatible products.
