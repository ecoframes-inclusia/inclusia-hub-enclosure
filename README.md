<!-- SPDX-FileCopyrightText: 2026 EcoFrames non-profit organisation and contributors -->
<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# Inclusia Hub case: set v1.0.0-rc.3 (8-inch screen), and a 7-inch flat front

**Status: release candidate.** Every fit and heat statement comes from the 3D model or from calculation. There are no measured values yet.

![Three views of the Inclusia Hub in a row. Left: the black case from behind without its back panel. Six green cards stand upright on the Motherboard, next to a beige fan. In front of the cards lies the smaller HALL Board. Middle: the parts of the Hub float apart, with labels for the S31 Cards, P4 Cards, Audio OUT Card, Audio IN Card, HALL Board, Motherboard and Power Board. Around them are the sloped front with the screen, the top cover with two round metal buttons, two side walls, the base plate, and the back panel with four antennas. Right: the closed case from behind, with four black antennas above twelve round metal audio sockets. Below them is a row of smaller connectors, with raised symbols under many of them.](pictures/Inclusia_Hub_v1.0.0-rc.2_open_exploded_closed.jpg)

*The Inclusia Hub in the case set v1.0.0-rc.2 with the 8-inch front, shown from its design files: open from behind, exploded view, and closed from behind. The open view leaves out the rear card guide, light fibres and cables. The exploded view leaves out rods, nuts, light fibres, small spacers and cables. The screen shows example content.*

This is the metal case of the Inclusia Hub, a box that sends audio description, hearing-aid sound and subtitles to people in a cinema or theatre. It holds one Motherboard, one HALL Board, one Power Board, up to seven plug-in cards, a touch screen (8-inch, or 7-inch with the flat front) and a fan. Any card fits in any slot.

## This repository

This repository holds the case only. The boards, their documents and the test report are in
[inclusia-hub-hardware](https://github.com/ecoframes-inclusia/inclusia-hub-hardware), the firmware in
[inclusia-hub-firmware](https://github.com/ecoframes-inclusia/inclusia-hub-firmware). Until 28 December 2026 the case was in the
`enclosure/` folder of inclusia-hub-hardware. It moved here with its three releases, [enclosure-v1.0.0-rc.1](https://github.com/ecoframes-inclusia/inclusia-hub-enclosure/releases/tag/enclosure-v1.0.0-rc.1),
[case-set-8in-v1.0.0-rc.2](https://github.com/ecoframes-inclusia/inclusia-hub-enclosure/releases/tag/case-set-8in-v1.0.0-rc.2) and [case-set-8in-v1.0.0-rc.3](https://github.com/ecoframes-inclusia/inclusia-hub-enclosure/releases/tag/case-set-8in-v1.0.0-rc.3); the
files of each set are unchanged. The 7-inch flat front has its own release,
[case-front-7in-flat-v1.0.0-rc.1](https://github.com/ecoframes-inclusia/inclusia-hub-enclosure/releases/tag/case-front-7in-flat-v1.0.0-rc.1).

Questions about the case go to the [Discussions of the organisation](https://github.com/orgs/ecoframes-inclusia/discussions),
which all its repositories share.

## Which parts you need

| Your boards | Back panel | All other parts |
|---|---|---|
| Motherboard v1.0.0-rc.2 or v1.0.0-rc.3 with **HALL Board v1.0.0-rc.2** | CASE-BP-DE9C-MP | the same |
| Motherboard v1.0.0-rc.2 or v1.0.0-rc.3 with **HALL Board v1.0.0-rc.1** | CASE-BP-DE9L-MP | the same |

| Your screen | Front parts |
|---|---|
| 8-inch, Waveshare 8-DSI-TOUCH-A | CASE-FP-8IN and its four screen clamps (in set v1.0.0-rc.3) |
| 7-inch, Waveshare 7inch DSI LCD (H) | CASE-FP-7IN-FLAT alone, the screen taped in (its own release) |

The parts were drawn for Motherboard v1.0.0-rc.2. In v1.0.0-rc.3 only small parts moved, none added or taller, so it fits the same way (calculated from the board files).

## The parts

The parts are grouped by where they sit in the case, one folder for each group in [`parts/`](parts/). Each part has its own folder with its files (3D model, drawing or STL, engraving files where the part is marked), a README and a changelog.
The releases keep the order they were published in: in their tags and zips, all part folders of the case sets
v1.0.0-rc.2 and v1.0.0-rc.3 sit directly in `parts/`, without the groups.

![The Inclusia Hub taken apart. At the top, the lid with two round metal buttons. On the right, the back panel with four antennas and twelve round audio sockets. In the middle, six green cards stand in a row above the Motherboard and its black card guide, with the small HALL Board, a beige fan and the Power Board beside them. At the front left, the sloped front with the 8-inch screen. Under the Motherboard, the base plate. At the far left and far right, the two side walls.](pictures/Inclusia_Hub_v1.0.0-rc.2_exploded.jpg)

*The Hub taken apart, shown from its design files (case set v1.0.0-rc.2, with the 8-inch front). The view leaves out rods, nuts, light fibres, small spacers and cables. The screen shows example content.*

### Front, 8-inch screen (Waveshare 8-DSI-TOUCH-A)

| Part | Version | Qty | What | Material |
|---|---|---|---|---|
| [CASE-FP-8IN](parts/front/CASE-FP-8IN_v1.0.0-rc.5/README.md) | v1.0.0-rc.5 | 1 | Front panel for the 8-inch screen | Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised |
| [CASE-SCLL-8IN](parts/front/CASE-SCLL-8IN_v1.0.0-rc.2/README.md) | v1.0.0-rc.2 | 1 | Screen clamp, left, bottom (seen from the front) | Nylon PA12, 3D printed (MJF), black |
| [CASE-SCLU-8IN](parts/front/CASE-SCLU-8IN_v1.0.0-rc.1/README.md) | v1.0.0-rc.1 | 1 | Screen clamp, left, top (seen from the front) | Nylon PA12, 3D printed (MJF), black |
| [CASE-SCRL-8IN](parts/front/CASE-SCRL-8IN_v1.0.0-rc.2/README.md) | v1.0.0-rc.2 | 1 | Screen clamp, right, bottom (seen from the front) | Nylon PA12, 3D printed (MJF), black |
| [CASE-SCRU-8IN](parts/front/CASE-SCRU-8IN_v1.0.0-rc.1/README.md) | v1.0.0-rc.1 | 1 | Screen clamp, right, top (seen from the front) | Nylon PA12, 3D printed (MJF), black |

### Front, 7-inch screen (Waveshare 7inch DSI LCD (H))

Instead of the five parts above.

| Part | Version | Qty | What | Material |
|---|---|---|---|---|
| [CASE-FP-7IN-FLAT](parts/front/CASE-FP-7IN-FLAT_v1.0.0-rc.1/README.md) | v1.0.0-rc.1 | 1 | Front panel for the 7-inch screen, flat | Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised |

### Sides

| Part | Version | Qty | What | Material |
|---|---|---|---|---|
| [CASE-SWL-JACK](parts/sides/CASE-SWL-JACK_v1.0.0-rc.3/README.md) | v1.0.0-rc.3 | 1 | Left side wall with the headset jack | Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised |
| [CASE-JKB](parts/sides/CASE-JKB_v1.0.0-rc.2/README.md) | v1.0.0-rc.2 | 1 | Bush for the headset jack | POM-C (acetal), black, machined |
| [CASE-SWR](parts/sides/CASE-SWR_v1.0.0-rc.2/README.md) | v1.0.0-rc.2 | 1 | Right side wall (cools the Power Board) | Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised |

### Top and bottom

| Part | Version | Qty | What | Material |
|---|---|---|---|---|
| [CASE-TP-BTNR](parts/top-and-bottom/CASE-TP-BTNR_v1.0.0-rc.1/README.md) | v1.0.0-rc.1 | 1 | Lid with two buttons, front right | Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised |
| [CASE-BT-P200](parts/top-and-bottom/CASE-BT-P200_v1.0.0-rc.1/README.md) | v1.0.0-rc.1 | 1 | Floor | Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised |

### Inside

| Part | Version | Qty | What | Material |
|---|---|---|---|---|
| [CASE-CGF-P200](parts/inside/CASE-CGF-P200_v1.0.0-rc.1/README.md) | v1.0.0-rc.1 | 1 | Front card guide | Aluminium 6061-T6, CNC machined, hard anodised type III (electrically insulating) |
| [CASE-CGR-P200](parts/inside/CASE-CGR-P200_v1.0.0-rc.1/README.md) | v1.0.0-rc.1 | 1 | Rear card guide | Aluminium 6061-T6, CNC machined, hard anodised type III (electrically insulating) |
| [CASE-LBL-SLOTS](parts/inside/CASE-LBL-SLOTS_v1.0.0-rc.1/README.md) | v1.0.0-rc.1 | 1 | Slot labels (number and 12V) | Printed label film, matte white, black print |
| [CASE-PED](parts/inside/CASE-PED_v1.0.0-rc.1/README.md) | v1.0.0-rc.1 | 1 | Cooling block | Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised |
| [CASE-FTC-P200](parts/inside/CASE-FTC-P200_v1.0.0-rc.1/README.md) | v1.0.0-rc.1 | 1 | Clip for the two light fibres | Nylon PA12, 3D printed (MJF), black |
| [CASE-L3C](parts/inside/CASE-L3C_v1.0.0-rc.1/README.md) | v1.0.0-rc.1 | 1 | Clip for the light of input 3 | Nylon PA12, 3D printed (MJF), black |

### Back

| Part | Version | Qty | What | Material |
|---|---|---|---|---|
| [CASE-BP-DE9C-MP](parts/back/CASE-BP-DE9C-MP_v1.0.0-rc.1/README.md) | v1.0.0-rc.1 | 1 | Back panel for HALL Board v1.0.0-rc.2 | Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised |
| [CASE-BP-DE9L-MP](parts/back/CASE-BP-DE9L-MP_v1.0.0-rc.1/README.md) | v1.0.0-rc.1 | 1 | Back panel for HALL Board v1.0.0-rc.1 | Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised |

A case takes one front (8-inch or 7-inch) and one of the two back panels; of every other part you need one.

## Documents

| Read this | To learn |
|---|---|
| [PURCHASED_PARTS.md](PURCHASED_PARTS.md) | what to buy: screws, standoffs, sockets, fan, pads, leads |
| [ASSEMBLY_NOTES.md](ASSEMBLY_NOTES.md) | how to put this set together, and what differs from the earlier assembly guide |
| each part's `README.md` | what the part is, what it fits, its limits, and the part in words for screen-reader users |
| [SAFETY_AND_MOUNTING.md](SAFETY_AND_MOUNTING.md) | read this before you switch it on |
| [CHANGELOG.md](CHANGELOG.md) | what changed and what is still open |

## The earlier case files

The case release v1.0.0-rc.1 (release [enclosure-v1.0.0-rc.1](https://github.com/ecoframes-inclusia/inclusia-hub-enclosure/releases/tag/enclosure-v1.0.0-rc.1)) was made for the Motherboard v1.0.0-rc.1. For the Motherboard v1.0.0-rc.2 and v1.0.0-rc.3, this set replaces every case part of that release. Don't mix parts of the two. That release keeps the earlier files and its assembly guide, which the assembly notes of this set refer to. Material and finish of the new parts are on their drawings and in their `README.md` files.

## Licences

- Hardware design files (STEP, STL, drawings, engraving): CERN-OHL-S-2.0.
- Documents and pictures: CC BY-SA 4.0.
- The lettering uses the typeface Jost (SIL Open Font License 1.1).
- The case is made to hold parts from other makers. We name them, but their 3D models and drawings are theirs and are not included.

Made by EcoFrames non-profit organisation and contributors.
