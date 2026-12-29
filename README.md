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

In the tables below, the pictures show each part turning, one turn in about 8 seconds. If your system asks for reduced
motion, you see a still picture instead. The slot labels are always a still picture; it opens their drawing. Click any
other picture to turn and zoom the part yourself in GitHub's 3D viewer. The pictures and 3D views are made from the
parts' STEP files: they are computer images, not photographs, colour and finish are approximate, and each part is scaled
to fill its picture. A printed part opens its own STL file; the other parts open a copy for viewing in
[`pictures/3d-view/`](pictures/3d-view/). To make a part, use the files in its own folder.

### Front, 8-inch screen (Waveshare 8-DSI-TOUCH-A)

<table>
<tr><th width="130">3D view</th><th>Part</th><th>Version</th><th>Qty</th><th>What</th><th>Material</th></tr>
<tr><td><a href="pictures/3d-view/CASE-FP-8IN_v1.0.0-rc.5_view.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-FP-8IN_v1.0.0-rc.5.jpg"><img src="pictures/parts/CASE-FP-8IN_v1.0.0-rc.5.gif" width="120" alt="CASE-FP-8IN, front panel for the 8-inch screen: a black wedge-shaped aluminium frame, 230 by 136 mm, with a large window for the screen. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/front/CASE-FP-8IN_v1.0.0-rc.5/README.md">CASE-FP-8IN</a></td><td>v1.0.0-rc.5</td><td>1</td><td>Front panel for the 8-inch screen</td><td>Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised</td></tr>
<tr><td><a href="parts/front/CASE-SCLL-8IN_v1.0.0-rc.2/CASE-SCLL-8IN_v1.0.0-rc.2.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-SCLL-8IN_v1.0.0-rc.2.jpg"><img src="pictures/parts/CASE-SCLL-8IN_v1.0.0-rc.2.gif" width="120" alt="CASE-SCLL-8IN, screen clamp, left, bottom: a small black printed bracket with a thin tab and a thicker foot, each with one screw hole. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/front/CASE-SCLL-8IN_v1.0.0-rc.2/README.md">CASE-SCLL-8IN</a></td><td>v1.0.0-rc.2</td><td>1</td><td>Screen clamp, left, bottom (seen from the front)</td><td>Nylon PA12, 3D printed (MJF), black</td></tr>
<tr><td><a href="parts/front/CASE-SCLU-8IN_v1.0.0-rc.1/CASE-SCLU-8IN_v1.0.0-rc.1.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-SCLU-8IN_v1.0.0-rc.1.jpg"><img src="pictures/parts/CASE-SCLU-8IN_v1.0.0-rc.1.gif" width="120" alt="CASE-SCLU-8IN, screen clamp, left, top: a small black printed bracket with a thin tab and a thicker foot, each with one screw hole. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/front/CASE-SCLU-8IN_v1.0.0-rc.1/README.md">CASE-SCLU-8IN</a></td><td>v1.0.0-rc.1</td><td>1</td><td>Screen clamp, left, top (seen from the front)</td><td>Nylon PA12, 3D printed (MJF), black</td></tr>
<tr><td><a href="parts/front/CASE-SCRL-8IN_v1.0.0-rc.2/CASE-SCRL-8IN_v1.0.0-rc.2.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-SCRL-8IN_v1.0.0-rc.2.jpg"><img src="pictures/parts/CASE-SCRL-8IN_v1.0.0-rc.2.gif" width="120" alt="CASE-SCRL-8IN, screen clamp, right, bottom: a small black printed bracket with a thin tab and a thicker foot, each with one screw hole. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/front/CASE-SCRL-8IN_v1.0.0-rc.2/README.md">CASE-SCRL-8IN</a></td><td>v1.0.0-rc.2</td><td>1</td><td>Screen clamp, right, bottom (seen from the front)</td><td>Nylon PA12, 3D printed (MJF), black</td></tr>
<tr><td><a href="parts/front/CASE-SCRU-8IN_v1.0.0-rc.1/CASE-SCRU-8IN_v1.0.0-rc.1.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-SCRU-8IN_v1.0.0-rc.1.jpg"><img src="pictures/parts/CASE-SCRU-8IN_v1.0.0-rc.1.gif" width="120" alt="CASE-SCRU-8IN, screen clamp, right, top: a small black printed bracket with a thin tab and a thicker foot, each with one screw hole. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/front/CASE-SCRU-8IN_v1.0.0-rc.1/README.md">CASE-SCRU-8IN</a></td><td>v1.0.0-rc.1</td><td>1</td><td>Screen clamp, right, top (seen from the front)</td><td>Nylon PA12, 3D printed (MJF), black</td></tr>
</table>

### Front, 7-inch screen (Waveshare 7inch DSI LCD (H))

Instead of the five parts above.

<table>
<tr><th width="130">3D view</th><th>Part</th><th>Version</th><th>Qty</th><th>What</th><th>Material</th></tr>
<tr><td><a href="pictures/3d-view/CASE-FP-7IN-FLAT_v1.0.0-rc.1_view.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-FP-7IN-FLAT_v1.0.0-rc.1.jpg"><img src="pictures/parts/CASE-FP-7IN-FLAT_v1.0.0-rc.1.gif" width="120" alt="CASE-FP-7IN-FLAT, front panel for the 7-inch screen: a flat black aluminium plate, 230 by 136 mm, with a large window for the screen. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/front/CASE-FP-7IN-FLAT_v1.0.0-rc.1/README.md">CASE-FP-7IN-FLAT</a></td><td>v1.0.0-rc.1</td><td>1</td><td>Front panel for the 7-inch screen, flat</td><td>Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised</td></tr>
</table>

### Sides

<table>
<tr><th width="130">3D view</th><th>Part</th><th>Version</th><th>Qty</th><th>What</th><th>Material</th></tr>
<tr><td><a href="pictures/3d-view/CASE-SWL-JACK_v1.0.0-rc.3_view.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-SWL-JACK_v1.0.0-rc.3.jpg"><img src="pictures/parts/CASE-SWL-JACK_v1.0.0-rc.3.gif" width="120" alt="CASE-SWL-JACK, left side wall: a black aluminium wall, 138 by 136 mm, with rounded outer edges, grooves on the inside and a hole for the headset jack. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/sides/CASE-SWL-JACK_v1.0.0-rc.3/README.md">CASE-SWL-JACK</a></td><td>v1.0.0-rc.3</td><td>1</td><td>Left side wall with the headset jack</td><td>Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised</td></tr>
<tr><td><a href="pictures/3d-view/CASE-JKB_v1.0.0-rc.2_view.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-JKB_v1.0.0-rc.2.jpg"><img src="pictures/parts/CASE-JKB_v1.0.0-rc.2.gif" width="120" alt="CASE-JKB, bush for the headset jack: a small black plastic part, a round tube on an oval flange with two screw holes. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/sides/CASE-JKB_v1.0.0-rc.2/README.md">CASE-JKB</a></td><td>v1.0.0-rc.2</td><td>1</td><td>Bush for the headset jack</td><td>POM-C (acetal), black, machined</td></tr>
<tr><td><a href="pictures/3d-view/CASE-SWR_v1.0.0-rc.2_view.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-SWR_v1.0.0-rc.2.jpg"><img src="pictures/parts/CASE-SWR_v1.0.0-rc.2.gif" width="120" alt="CASE-SWR, right side wall: a black aluminium wall, 138 by 136 mm, with rounded outer edges, grooves on the inside and cooling slots on the outside in the shape of a sound wave. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/sides/CASE-SWR_v1.0.0-rc.2/README.md">CASE-SWR</a></td><td>v1.0.0-rc.2</td><td>1</td><td>Right side wall (cools the Power Board)</td><td>Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised</td></tr>
</table>

### Top and bottom

<table>
<tr><th width="130">3D view</th><th>Part</th><th>Version</th><th>Qty</th><th>What</th><th>Material</th></tr>
<tr><td><a href="pictures/3d-view/CASE-TP-BTNR_v1.0.0-rc.1_view.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-TP-BTNR_v1.0.0-rc.1.jpg"><img src="pictures/parts/CASE-TP-BTNR_v1.0.0-rc.1.gif" width="120" alt="CASE-TP-BTNR, lid: a thin black aluminium plate, 214 by 138 mm, with two round holes for the push buttons. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/top-and-bottom/CASE-TP-BTNR_v1.0.0-rc.1/README.md">CASE-TP-BTNR</a></td><td>v1.0.0-rc.1</td><td>1</td><td>Lid with two buttons, front right</td><td>Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised</td></tr>
<tr><td><a href="pictures/3d-view/CASE-BT-P200_v1.0.0-rc.1_view.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-BT-P200_v1.0.0-rc.1.jpg"><img src="pictures/parts/CASE-BT-P200_v1.0.0-rc.1.gif" width="120" alt="CASE-BT-P200, floor: a thin black aluminium plate, 214 by 138 mm, with many small screw holes and two groups of slots. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/top-and-bottom/CASE-BT-P200_v1.0.0-rc.1/README.md">CASE-BT-P200</a></td><td>v1.0.0-rc.1</td><td>1</td><td>Floor</td><td>Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised</td></tr>
</table>

### Inside

<table>
<tr><th width="130">3D view</th><th>Part</th><th>Version</th><th>Qty</th><th>What</th><th>Material</th></tr>
<tr><td><a href="pictures/3d-view/CASE-CGF-P200_v1.0.0-rc.1_view.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-CGF-P200_v1.0.0-rc.1.jpg"><img src="pictures/parts/CASE-CGF-P200_v1.0.0-rc.1.gif" width="120" alt="CASE-CGF-P200, front card guide: a dark aluminium comb, 149 mm long, with seven grooves for the cards. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/inside/CASE-CGF-P200_v1.0.0-rc.1/README.md">CASE-CGF-P200</a></td><td>v1.0.0-rc.1</td><td>1</td><td>Front card guide</td><td>Aluminium 6061-T6, CNC machined, hard anodised type III (electrically insulating)</td></tr>
<tr><td><a href="pictures/3d-view/CASE-CGR-P200_v1.0.0-rc.1_view.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-CGR-P200_v1.0.0-rc.1.jpg"><img src="pictures/parts/CASE-CGR-P200_v1.0.0-rc.1.gif" width="120" alt="CASE-CGR-P200, rear card guide: a dark aluminium comb, 149 mm long, with seven grooves for the cards and a tall upright strip at one end with two screw holes. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/inside/CASE-CGR-P200_v1.0.0-rc.1/README.md">CASE-CGR-P200</a></td><td>v1.0.0-rc.1</td><td>1</td><td>Rear card guide</td><td>Aluminium 6061-T6, CNC machined, hard anodised type III (electrically insulating)</td></tr>
<tr><td><a href="parts/inside/CASE-LBL-SLOTS_v1.0.0-rc.1/CASE-LBL-SLOTS_v1.0.0-rc.1.pdf"><img src="pictures/parts/CASE-LBL-SLOTS_v1.0.0-rc.1.png" width="120" alt="CASE-LBL-SLOTS, slot labels: small white labels, each with a slot number and 12V; the picture shows the labels for slots 1 and 2, from its drawing. Opens the drawing (PDF)."></a></td><td><a href="parts/inside/CASE-LBL-SLOTS_v1.0.0-rc.1/README.md">CASE-LBL-SLOTS</a></td><td>v1.0.0-rc.1</td><td>1</td><td>Slot labels (number and 12V)</td><td>Printed label film, matte white, black print</td></tr>
<tr><td><a href="pictures/3d-view/CASE-PED_v1.0.0-rc.1_view.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-PED_v1.0.0-rc.1.jpg"><img src="pictures/parts/CASE-PED_v1.0.0-rc.1.gif" width="120" alt="CASE-PED, cooling block: a small black aluminium block, 27 by 27 mm, with two thin ears, each with one screw hole. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/inside/CASE-PED_v1.0.0-rc.1/README.md">CASE-PED</a></td><td>v1.0.0-rc.1</td><td>1</td><td>Cooling block</td><td>Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised</td></tr>
<tr><td><a href="parts/inside/CASE-FTC-P200_v1.0.0-rc.1/CASE-FTC-P200_v1.0.0-rc.1.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-FTC-P200_v1.0.0-rc.1.jpg"><img src="pictures/parts/CASE-FTC-P200_v1.0.0-rc.1.gif" width="120" alt="CASE-FTC-P200, clip for the two light fibres: a small black printed block with two tilted holes and two screw holes. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/inside/CASE-FTC-P200_v1.0.0-rc.1/README.md">CASE-FTC-P200</a></td><td>v1.0.0-rc.1</td><td>1</td><td>Clip for the two light fibres</td><td>Nylon PA12, 3D printed (MJF), black</td></tr>
<tr><td><a href="parts/inside/CASE-L3C_v1.0.0-rc.1/CASE-L3C_v1.0.0-rc.1.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-L3C_v1.0.0-rc.1.jpg"><img src="pictures/parts/CASE-L3C_v1.0.0-rc.1.gif" width="120" alt="CASE-L3C, clip for the light of input 3: a tiny black printed bracket with one screw hole. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/inside/CASE-L3C_v1.0.0-rc.1/README.md">CASE-L3C</a></td><td>v1.0.0-rc.1</td><td>1</td><td>Clip for the light of input 3</td><td>Nylon PA12, 3D printed (MJF), black</td></tr>
</table>

### Back

<table>
<tr><th width="130">3D view</th><th>Part</th><th>Version</th><th>Qty</th><th>What</th><th>Material</th></tr>
<tr><td><a href="pictures/3d-view/CASE-BP-DE9C-MP_v1.0.0-rc.1_view.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-BP-DE9C-MP_v1.0.0-rc.1.jpg"><img src="pictures/parts/CASE-BP-DE9C-MP_v1.0.0-rc.1.gif" width="120" alt="CASE-BP-DE9C-MP, back panel for HALL Board v1.0.0-rc.2: a black aluminium plate, 230 by 136 mm, with twelve round holes for the audio sockets and smaller openings for the other sockets. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/back/CASE-BP-DE9C-MP_v1.0.0-rc.1/README.md">CASE-BP-DE9C-MP</a></td><td>v1.0.0-rc.1</td><td>1</td><td>Back panel for HALL Board v1.0.0-rc.2</td><td>Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised</td></tr>
<tr><td><a href="pictures/3d-view/CASE-BP-DE9L-MP_v1.0.0-rc.1_view.stl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="pictures/parts/CASE-BP-DE9L-MP_v1.0.0-rc.1.jpg"><img src="pictures/parts/CASE-BP-DE9L-MP_v1.0.0-rc.1.gif" width="120" alt="CASE-BP-DE9L-MP, back panel for HALL Board v1.0.0-rc.1: a black aluminium plate, 230 by 136 mm, with twelve round holes for the audio sockets and smaller openings for the other sockets. Opens the part in the 3D viewer."></picture></a></td><td><a href="parts/back/CASE-BP-DE9L-MP_v1.0.0-rc.1/README.md">CASE-BP-DE9L-MP</a></td><td>v1.0.0-rc.1</td><td>1</td><td>Back panel for HALL Board v1.0.0-rc.1</td><td>Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised</td></tr>
</table>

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
