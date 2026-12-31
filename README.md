<!-- SPDX-License-Identifier: CERN-OHL-S-2.0 -->
<!-- Copyright (C) 2026 Louis Brooks -->

# tarn-4

This repository provides the hardware design for TARN-4, a drone synth based on an STM32H743 microcontroller, with 11 pots, an OLED, a microSD card, MIDI in, and line and headphone outputs on one 96.5 mm square board.

I chose the STM32H743 (specifically STM32H743VGT6) since it contains 1MB of RAM and flash. This allowed a decent amount of space for audio buffers and echo delay as well as a good amount of analogue inputs. The purpose of the design was a drone synth as well, so having the 480MHz clock for layering multiple oscillators was also beneficial. There is also a chip with 2MB flash (STM32H743VIT6) which has not much additional cost but had longer lead time and less availability at JLCPCB - it has the same pinout as the STM32H743VGT6 so could be drop in replacement.

![TARN-4 panel side, 3D render](hardware/images/tarn_4_3d_panel_side.png)

This repo holds hardware files only. I wrote code for the board, but it is a bit of a mess so am not publishing it here. My main interest is in the hardware design, and sharing this repo with an LLM should allow you to create functional firmware for this board anyway.

There were no issues in the bring up of the board and have used it for around 100hrs previously to publishing this project.


## Repository layout

| Folder | Contents | Licence |
|---|---|---|
| [`hardware/`](hardware/) | Schematic, PCB, BOM and assembly files, and the hardware documentation | CERN-OHL-S-2.0 |

## Status

- Revision v0.1. The EasyEDA Pro project, schematic and PCB PDFs, Gerbers, BOM, pick-and-place list and board images are all here: see [`hardware/README.md`](hardware/README.md#files-in-this-folder).
- Known issues are listed in [`hardware/README.md`](hardware/README.md#known-issues-in-this-revision).
## Sound demo
These are some quick sample audio recorded from the USB-C jack into audacity.

https://github.com/user-attachments/assets/cc74341a-2862-4e08-a03c-8e87be72e324

https://github.com/user-attachments/assets/f12fe574-0343-4c93-a5e6-f360749cb13b

https://github.com/user-attachments/assets/315c8ee5-0ccb-45b6-bdd5-bf74bde81fae

## Licence and credits

Copyright (C) 2026 Louis Brooks.

The hardware files in this repository (`hardware/`: schematic, PCB, BOM, placement files and the hardware documentation) are released under the **CERN Open Hardware Licence Version 2 - Strongly Reciprocal** (`CERN-OHL-S-2.0`). The standard notice, including the requirement to keep the source location with any product you make from this design, is in [`hardware/README.md`](hardware/README.md#licence-and-credits).
