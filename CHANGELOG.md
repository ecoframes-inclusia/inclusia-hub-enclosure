<!-- SPDX-FileCopyrightText: 2026 EcoFrames non-profit organisation and contributors -->
<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# Changelog

## Unreleased

- README: in the parts tables, a turning picture of every part, made from its STEP file; a click opens the part in
  GitHub's 3D viewer. Parts without an STL file of their own open a copy for viewing in `pictures/3d-view/`. The slot
  labels have no 3D model: their picture shows the labels and opens the drawing. The part files are unchanged.
- New: a 7-inch flat front, CASE-FP-7IN-FLAT v1.0.0-rc.1, for the Waveshare 7inch DSI LCD (H), in its own release.
  Set v1.0.0-rc.3 is unchanged.
- The case moved from the `enclosure/` folder of [inclusia-hub-hardware](https://github.com/ecoframes-inclusia/inclusia-hub-hardware) to this
  repository, with its three releases. The files of each set are unchanged; the NOTICE gives the new Source Location.
- The part folders are grouped by where the parts sit in the case: `parts/front`, `parts/sides`,
  `parts/top-and-bottom`, `parts/inside` and `parts/back`. The files in them are unchanged.

## Set v1.0.0-rc.3 (release candidate)

Only the front panel and one bonding lead differ from set v1.0.0-rc.2. All other parts are the same files.

- Front panel CASE-FP-8IN v1.0.0-rc.5: changed so that a milling tool can reach every cut, and drawn with real dimensions.
- The bonding thread of the front panel (point 9) moved from the lower inside edge to above the screen.
- The bonding lead between points 8 and 9 is now 180 long (was 80), in a sleeve (length estimated).
- Lead lengths: check the new lead 8 to 9 when you assemble a set.

## Set v1.0.0-rc.2 (release candidate)

The case for the Motherboard v1.0.0-rc.2 and v1.0.0-rc.3 with the 8-inch screen.

- Card guides for seven slots at 20 mm pitch; every card fits every slot.
- Two back panels, one for each HALL Board version. Motherboard sockets level with the outside. Power only through the Motherboard.
- Infrared window in the front panel.
- Threaded headset jack in a plastic bush in the left wall.
- Right wall with room for a wider Power Board later.
- Buttons at the front right of the lid.
- New spacer and screw lengths under the Motherboard (6 mm spacers, M2.5 x 4 and M2.5 x 8).

## Still open

- Nothing has been measured on real parts yet.
- Heat: calculated only. A bench test can still change the right wall.
- Card slots: type and source of the pads, wave strips and leaf springs.
- Lead lengths: infrared receiver, screen flat cable, antennas, back panel.
- Button part code, LED type, fibre lengths, XLR screw length.
- The serial socket of the HALL Board v1.0.0-rc.2: thread length of its posts, checked at assembly.
