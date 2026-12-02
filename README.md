# VAIO P boards

KiCad sources for the boards in fabPlane's
[VAIO P replacement](https://fabplane.com/team/vaio-p/) build: a Raspberry Pi
Compute Module 5 logic board set for the 2009 Sony VAIO P that keeps the
original panel, keyboard, pointing stick and chassis.

| | |
| --- | --- |
| ![CM5 carrier R1N](cm5-carrier/renders/perspective.png) **CM5 carrier** | ![Combined I/O C6](combined-io/renders/perspective.png) **Combined I/O** |
| ![Right-hand port board RH-A21.8](rh-port-board/renders/perspective.png) **Right-hand port board** | ![Battery test board A7.4](battery-test-board/renders/perspective.png) **Battery test board** |

Each board directory has a `renders/` folder with top, bottom and perspective
views from KiCad's 3D renderer. The carrier's top and perspective views show it
with a Compute Module 5 fitted.

| Directory | Board | Revision | Size | Layers |
| --- | --- | --- | --- | --- |
| `cm5-carrier/` | CM5 carrier: Compute Module 5, M.2 2230 NVMe, USB 3 host port, microSD, HDMI over FFC, 40-pin link to the I/O board | R1N-R105DNP123 | 124 × 52 mm | 6 |
| `combined-io/` | Combined I/O: LVDS display bridge and backlight, keyboard and pointing stick controller, USB-C PD input and battery charger, USB 2 hub | C6-J5OFF123 | 74.9 × 65.4 mm | 8 |
| `rh-port-board/` | Right-hand port board: two external USB-C host sockets on a 12-pin USB 2 link | RH-A21.8 | 81.55 × 19.8 mm | 4 |
| `battery-test-board/` | Bench battery board: charger, power path and Sony pack interface, used to prove the battery circuit before it was merged into C6 | SV-Test A7.4 | 74 × 92 mm | 4 |

The carrier, combined I/O board and port board are the three boards that go
in the machine. The battery test board is a bench board; its circuit now lives
on the combined I/O board.

## Status

`cm5-carrier` and `combined-io` are the paired fab123 release of
16 November 2026. Both passed their release checks, including schematic and
PCB parity. Neither has been ordered, assembled or powered at this revision,
so treat them as unproven hardware. Earlier revisions of the carrier have
booted a CM5, and the A7.4 battery test board has run on the bench.

## Opening the projects

The carrier, combined I/O and port board files are saved by a KiCad 10.99
nightly build, so they need KiCad nightly (or KiCad 11 once released). KiCad 10
opens the battery test board.

Footprint and symbol libraries are project-local. The 3D models the boards
reference by project path are included. `combined-peripheral-a0/` holds two
models that `combined-io` references by a relative path. A few simplified
envelope models are not included, so some parts render without a body.

## Provenance

These files are byte-for-byte copies of the release projects in fabPlane's
working repositories. Each PCB can be checked against its SHA-256:

| File | SHA-256 |
| --- | --- |
| `cm5-carrier/vaio_cm5_carrier.kicad_pcb` | `49003b871e1b3f96c26b344995e7baccd722ccc931ef0f146e88d993ddd3d0f2` |
| `combined-io/C6.kicad_pcb` | `fd8ffc5cfcfebfa14ffdff12a423901c3b4acc9b74eef0a1021fc6cb69770477` |
| `rh-port-board/RH_A21.8.kicad_pcb` | `79c98969884ca45587a5fd3213b8718cd9f7a5b0412c337b64f2d16d05ab76e5` |
| `battery-test-board/sv-test-battery-a7.4.kicad_pcb` | `8c4a5d9aac5378899f3e2b747994cc7e5cbd6fed2a1ee19f4edf4f2d0802d050` |

The CM5 carrier descends from
[CM5 MINIMA Rev 2](https://github.com/piecol/CM5_MINIMA_REV2) by Pierluigi
Colangeli. The display circuit on the combined I/O board descends from
[Project Koyomi](https://github.com/exentio/koyomi-lvds-hat) by Exentio. Both
are licensed under CERN-OHL-S-2.0.

## Licence

CERN Open Hardware Licence Version 2 - Strongly Reciprocal. See `LICENSE`.
Manufacturer 3D models keep their own terms.
