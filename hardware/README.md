<!-- SPDX-License-Identifier: CERN-OHL-S-2.0 -->
<!-- Copyright (C) 2026 Louis Brooks -->

# tarn-4 hardware

Hardware design files and documentation for **TARN-4**, a drone synth based on an STM32H743 microcontroller. Firmware is not included.

Values, nets and pin numbers below were read from the EasyEDA Pro project file.

## At a glance

| Item | Value |
|---|---|
| Revision | v0.1 (schematic title blocks and board silkscreen); board last edited 1 December 2026 |
| EDA tool | EasyEDA Pro (`tarn_4.epro2`) |
| Board | One board, 96.5 x 96.5 mm, four copper layers, both inner layers GND planes, 2.7 mm corner holes tied to GND |
| Sides | Pots, OLED, encoder, three buttons and five LEDs on the bottom layer (the panel side); everything else on the top layer |
| MCU | STM32H743VGT6 (U4), 8 MHz crystal |
| Audio | PCM5102A DAC (U5), line out (J5), TPA6138A2 headphone amplifier at gain -1 (U7), headphone out (J4) |
| MIDI | Input only, H11L1 optocoupler (U6), 3.5 mm TRS Type A (J6) |
| Storage | microSD, 4-bit SDMMC (J3) |
| Controls | 11 pots, rotary encoder with switch, LAYER, HOLD and SEED buttons, 0.96 in OLED (J7), four layer LEDs on a PCA9536 (U8), status LED |
| Power | USB-C, 5 V only |
| Parts | 148 on the board, including 10 test points |

## Files in this folder

| File | Contents |
|---|---|
| [`tarn_4.epro2`](tarn_4.epro2) | EasyEDA Pro project: schematic (5 pages) and PCB |
| [`schematic/tarn_4_schematic.pdf`](schematic/tarn_4_schematic.pdf) | Schematic, 5 pages |
| [`pcb/tarn_4_pcb.pdf`](pcb/tarn_4_pcb.pdf) | Assembly drawings, parts list, layer views and drill drawing |
| [`gerber/tarn_4_gerbers.zip`](gerber/tarn_4_gerbers.zip) | Gerbers, drill files and flying-probe netlist |
| [`bom/tarn_4_bom.csv`](bom/tarn_4_bom.csv) | BOM with LCSC numbers, generated from the project file in EasyEDA's column layout (UTF-16, tab-separated) |
| [`cpl/tarn_4_cpl.csv`](cpl/tarn_4_cpl.csv), [`.xlsx`](cpl/tarn_4_cpl.xlsx) | Pick-and-place list. The CSV is EasyEDA's export (UTF-16, tab-separated) and the XLSX is the same table |

The EasyEDA exports are from 26 December 2026. Files inside the Gerber zip keep EasyEDA's names, which JLCPCB recognises.

| Image | File |
|---|---|
| 3D render, panel side (bottom layer) | [`images/tarn_4_3d_panel_side.png`](images/tarn_4_3d_panel_side.png) |
| 3D render, component side (top layer) | [`images/tarn_4_3d_component_side.png`](images/tarn_4_3d_component_side.png) |
| Layout, top layer | [`images/tarn_4_layout_top_layer.png`](images/tarn_4_layout_top_layer.png) |
| Layout, bottom layer, seen through the board from the top (not mirrored) | [`images/tarn_4_layout_bottom_layer.png`](images/tarn_4_layout_bottom_layer.png) |
| Schematic page 1, Power | [`images/tarn_4_schematic_1_power.png`](images/tarn_4_schematic_1_power.png) |
| Schematic page 2, MCU | [`images/tarn_4_schematic_2_mcu.png`](images/tarn_4_schematic_2_mcu.png) |
| Schematic page 3, Storage | [`images/tarn_4_schematic_3_storage.png`](images/tarn_4_schematic_3_storage.png) |
| Schematic page 4, Audio | [`images/tarn_4_schematic_4_audio.png`](images/tarn_4_schematic_4_audio.png) |
| Schematic page 5, Control | [`images/tarn_4_schematic_5_control.png`](images/tarn_4_schematic_5_control.png) |

### Checks on these files

Done on 26 December 2026. EasyEDA's DRC came back clean, and the points below were checked by reading the files.

* Schematic and board agree: 148 parts, 520 pins, 99 nets.
* Gerbers and board agree on every pin, net and via, with no shorts, opens or unconnected copper.
* The pick-and-place list matches the board for all 148 parts: position, side and rotation.
* Spacing, drill sizes and annular rings are within JLCPCB's four-layer limits. The narrowest gap between nets is 0.118 mm, on the bottom layer beside `DEBUG_SWO`.
* The pot mounting slots are 2.0 x 2.3 mm. JLCPCB recommends plated slots at least twice as long as they are wide, so its review may flag them.

## Power

```
USB-C (J1) VBUS, USBLC6-2SC6 ESD protection (D1)
 └─ U3 TPS25200 eFuse (R4 150 kΩ, 590-710 mA limit noted on the schematic) ── +5V
     ├─ U1 AMS1117-3.3 ── +3V3   MCU, DAC digital, microSD, OLED, LEDs, MIDI input
     │                     └─ R9 10 Ω ── VDDA   MCU analog supply and reference, pots
     └─ U2 TPS7A2033 ── +3V3A    DAC analog, headphone amplifier
```

D2 (FAULT) is driven by the eFuse's fault output.

## MCU pin map

| Pin | Port | Net | Function |
|---|---|---|---|
| 1 | PE2 | TP6 | MCLK test point |
| 2 | PE3 | `DAC_XSMT` | DAC and headphone amplifier mute, 10 kΩ pull-down |
| 3 | PE4 | `DAC_LRCK` | DAC word clock |
| 4 | PE5 | `DAC_BCK` | DAC bit clock |
| 5 | PE6 | `DAC_DIN` | DAC data |
| 12, 13 | PH0, PH1 | `CLK_IN`, `CLK_OUT` | 8 MHz crystal |
| 14 | NRST | `NRST` | RESET button, debug header |
| 22 | PA0 | `POT_DENSITY` | DENSITY pot (RV1) |
| 23 | PA1 | `POT_WET` | WET pot (RV6) |
| 24 | PA2 | `POT_RESTLESS` | RESTLESS pot (RV2) |
| 25 | PA3 | `MIDI_RX` | MIDI input, 1 kΩ pull-up |
| 28 | PA4 | `POT_SPACE` | SPACE pot (RV10) |
| 29 | PA5 | `POT_GRAVITY` | GRAVITY pot (RV5) |
| 30 | PA6 | `POT_REPEATS` | REPEATS pot (RV11) |
| 31 | PA7 | `POT_CHAOS` | CHAOS pot (RV9) |
| 32 | PC4 | `POT_TIME` | TIME pot (RV4) |
| 33 | PC5 | `POT_ROOT` | ROOT pot (RV7) |
| 34 | PB0 | `POT_TIMESCALE` | TIMESCALE pot (RV8) |
| 35 | PB1 | `POT_VOLUME` | VOLUME pot (RV3) |
| 57 | PD10 | `BTN_SEED` | SEED button, to GND |
| 58 | PD11 | `BTN_HOLD` | HOLD button, to GND |
| 59, 60, 61 | PD12, PD13, PD14 | `ENC_A`, `ENC_B`, `ENC_SW` | Encoder, to GND |
| 62 | PD15 | `BANK_SW` | LAYER button, to GND |
| 65, 66, 78, 79 | PC8, PC9, PC10, PC11 | `SD_D0` to `SD_D3` | microSD data, 47 kΩ pull-ups |
| 67 | PA8 | TP9 | MCO test point |
| 70, 71 | PA11, PA12 | `USB_DN`, `USB_DP` | USB |
| 72, 76, 89 | PA13, PA14, PB3 | `DEBUG_SWDIO`, `DEBUG_SWCLK`, `DEBUG_SWO` | Debug header J2 |
| 80 | PC12 | `SD_CK` | microSD clock through R7 33 Ω |
| 83 | PD2 | `SD_CMD` | microSD command, 47 kΩ pull-up |
| 84 | PD3 | `SD_DETECT` | Card detect, needs the internal pull-up |
| 92, 93 | PB6, PB7 | `DBG_TX`, `DBG_RX` | Debug UART on TP7 and TP10 |
| 94 | BOOT0 | `BOOT` | BOOT button to +3V3, 10 kΩ pull-down |
| 95, 96 | PB8, PB9 | `I2C_SCL`, `I2C_SDA` | OLED and PCA9536, 4.7 kΩ pull-ups |
| 98 | PE1 | `LED_STATUS` | Status LED (D4) |

The encoder and buttons have no external pull-ups. Each pot wiper is filtered by 1 kΩ and 100 nF. The PCA9536 outputs IO0 to IO3 sink layer LEDs I to IV, so a low output lights the LED.

## Jacks

| Jack | Tip (pin 5) | Ring (pin 2) | Sleeve (pin 1) |
|---|---|---|---|
| J5 line out | Left | Right | GND |
| J4 headphone out | Left | Right | GND |
| J6 MIDI in (TRS Type A) | Sink, to the optocoupler cathode | Source, through R17 220 Ω to the anode | Not connected |

## Known issues in this revision

* **U1 (AMS1117) heat:** it drops 5 V to 3.3 V for the whole digital rail, so it dissipates 1.7 W per amp of load. At the eFuse's 710 mA upper limit that is about 1.2 W in a SOT-223 package. I tested the board under full load and the AMS1117 never got hot to touch.

## Licence and credits

Copyright (C) 2026 Louis Brooks.
This source describes Open Hardware and is licensed under the CERN-OHL-S v2. You may redistribute and modify this source and make products using it under the terms of the CERN-OHL-S v2. This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-S v2 for applicable conditions. Source location: https://github.com/louiscbrooks23/tarn-4.

The licence also covers the original silkscreen artwork on both sides of the board.

The schematic symbols, footprints and 3D model references come from the EasyEDA and LCSC part libraries, and the EasyEDA logo is in the schematic title block. Those remain the property of their owners and are not licensed by this notice.

As required by the licence, if you make products from this design, keep this source location (or the location of your modified source) with them.
