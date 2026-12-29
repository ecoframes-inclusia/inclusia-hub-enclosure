<!-- SPDX-FileCopyrightText: 2026 EcoFrames non-profit organisation and contributors -->
<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# CASE-FP-7IN-FLAT v1.0.0-rc.1: Front panel for the 7-inch screen, flat

**Status: release candidate v1.0.0-rc.1.**

The front of the case, flat and upright (no tilt). The touch screen is taped into a shallow pocket in its face. The
infrared receiver sits behind the screen's glass.

![The closed Inclusia Hub case seen from the front left, with the flat 7-inch front: a dark screen sits flush in a flat black panel. The lid has two round openings for buttons at the front right, and the headset jack is low on the left wall. Shown from its design files; buttons and cables are left out and the feet are simplified.](../../../pictures/case_7in_front.png)

| | |
|---|---|
| Quantity | 1 |
| Material | Aluminium 6061-T6, CNC machined, bead blasted, black matte anodised |
| Screen | Waveshare 7inch DSI LCD (H) |
| Boards | Motherboard v1.0.0-rc.2 or v1.0.0-rc.3; HALL Board v1.0.0-rc.1 or v1.0.0-rc.2 |
| Goes with | the parts of case set v1.0.0-rc.3: both side walls, the lid, the floor, either back panel. Not with CASE-FP-8IN or the four 8-inch screen clamps |
| Files | `CASE-FP-7IN-FLAT_v1.0.0-rc.1.step`, `CASE-FP-7IN-FLAT_v1.0.0-rc.1.pdf`. No engraving files: this panel has no marking |

## What it replaces, and what stays

- **It replaces** CASE-FP-8IN and the four screen clamps CASE-SCLL-8IN, CASE-SCLU-8IN, CASE-SCRL-8IN and CASE-SCRU-8IN.
- **These parts of set v1.0.0-rc.3 stay the same:** CASE-SWL-JACK, CASE-JKB, CASE-SWR, CASE-TP-BTNR, CASE-BT-P200,
  CASE-CGF-P200, CASE-CGR-P200, CASE-LBL-SLOTS, CASE-PED, CASE-FTC-P200, CASE-L3C, and one back panel
  (CASE-BP-DE9C-MP or CASE-BP-DE9L-MP).
- **What it needs instead:** adhesive tape on the rim of the screen's glass, in place of the clamps and their screws; the
  infrared receiver behind the glass at the middle of the top edge, in place of the small window of the 8-inch front; and
  a shorter bonding lead between points 8 and 9.

## Safety and limits

- **One case takes one front:** this panel alone, or CASE-FP-8IN with its four clamps.
- Fit statements come from the 3D model, from calculation or from the maker's drawings. There are no measured values yet.
- **The screen:** the panel was drawn from Waveshare's outline drawing of the 7-DSI-TOUCH-A. Waveshare's outline drawing
  of the 7inch DSI LCD (H) gives the same sizes (compared by eye, size by size). Glass 189.32 x 120.24 x 0.70, corner
  radius 8; metal body 168.50 x 93.25. **The fit was not measured on a real screen.** Measure your own screen and its tape
  before any metal is cut.
- **The tape:** its type, thickness, holding strength and temperature limit are not in the maker's documents. The pocket
  is 1.0 deep, for a glass of 0.7 and a tape of about 0.3 (estimated).
- The maker asks for at least 0.5 A at 5 V for the screen. That is close to the limit of the P4 Card's 5 V output
  (calculated): check it with your screen.
- The length and the route of the DSI ribbon cable are open.
- The infrared receiver looks through the screen's black frame. Check that it receives before you close the case (see
  below).
- In the 3D model (Motherboard v1.0.0-rc.2, the part files of set v1.0.0-rc.3) nothing clashes with this panel with either
  HALL Board, and its back face (keys,
  pins, tie-rod threads) is the same as on CASE-FP-8IN.
- **Heat:** the heat calculations of the case were made with the 8-inch front; this front was not calculated.
- The maker's drawings and 3D models are theirs and are not included.
- If the drawing or this text differs from the STEP file, the STEP file is right.

## The part in words

All sizes in millimetres. "X" counts from the left edge seen from the front, "Z" from the bottom edge. No tolerance given:
ISO 2768 medium.

- A flat plate: front and back faces parallel and upright. Outside size 230 x 136, 12 thick, 15 over the keys and pins on
  the back. Outer corners R10.
- The front face is cosmetic: no clamp marks, tool marks or rack marks. Front edge chamfer 0.8 x 45 degrees.
- Glass pocket in the front face: 189.72 x 120.64 +0.1/0, corner radius 8.2, depth 1.0 +0.05/0, centred on the panel
  (X115, Z68). The screen glass and its tape fill it, flush with the face. The pocket floor is the bonding face of the
  tape: flat and clean.
- Screen window, through from the pocket floor to the back: X33.14 to 203.84, Z20.27 to 115.72 (170.7 x 95.45) +0.2/0,
  corner radius 1.7. A notch on its right edge for the screen's flex: X200.74 to 205.66, Z35.3 to 78.6, corner radius 1.7.
- 4 push-out holes, diameter 4, through from the pocket floor to the back, at X55 and X175, Z14 and Z122. They lie under
  the glass rim; they are for taking the screen out.
- Infrared receiver, behind the glass (no hole in the front face): a lens opening 4.6 x 7.8, corner radius 1.7, through
  the pocket floor at X115, Z119.2 to 127. Behind it, from the back: a receiver pocket 7.6 x 10.6, corner radius 1.7,
  Z119.2 to 129.8. Its floor is 3.1 +0.05/0 from the front face; the receiver rests on that floor, which sets its 0.15 gap
  to the screen (calculated). The pocket's lower face (Z119.2) sets the receiver's height.
- On the back: 4 keys and 10 pins locate the side walls, the same as on CASE-FP-8IN.
  - Keys: 4 x 6 -0.05/-0.10 tall, 3 high, corner radius 0.5. They sit in the channels of the tie rods with 0.3 room on
    each side.
  - Pins: 10 x diameter 5 -0.02/-0.05, 3 high, position ±0.05, at X7 and X223, Z44, 60, 76, 92 and 108.
- Threads, blind, from the back face: 4 x M4x0.7 in the keys, thread depth 7, drill 3.3 x 12 from the key top, at X9.5 and
  X220.5, Z28 and Z116. They hold the 4 tie rods. **Bare thread: no anodising inside** (electrical contact).
- One more thread for the electrical connection (bonding point 9): M3x0.5 blind, from the back face at X35, Z10. Drill
  2.5 x 6.5, thread depth 5, no break-through. **Bare thread: no anodising inside.**

## Fitting the screen and the receiver

1. Clean the glass pocket floor with isopropyl alcohol and let it dry. Keep silicone spray and oil away from it.
2. Infrared receiver TSOP38238, upside down (legs up), from the back:
   - **First try the closed frame.** Hold the screen's glass, at the middle of its top black frame, between a remote
     control and the receiver (wired up on the bench or in the box). Many black prints let infrared light (940 nm)
     through. If the receiver answers reliably at the normal distance, leave the frame closed.
   - Only if it does not: touch-sensor lines may run under the black frame. Look through the glass against a strong light
     first, and do not open the frame where lines run. Remove only the black print in a small spot (about 5 x 8) at the
     middle of the top frame, 10 above the picture. **Never drill the glass.** Cut the screen's tape at the same spot
     (about 6 x 9).
   - Upside down, the 3 legs point up. Bend them back towards the rear by 90 degrees, at least 1.5 from the body, holding
     the leg (not the body) while you bend it.
   - Push the receiver into its pocket, lens to the front, until it rests on the pocket floor and on the pocket's lower
     face.
   - Fix it with 2 dots of neutral-cure silicone or UV-curing acrylic. **No cyanoacrylate (superglue):** its fumes cloud
     the lens.
   - Solder the 200 mm 3-wire lead to the legs and put a sleeve over each joint (the panel is metal). Wiring (pin numbers
     as in the Vishay datasheet and on the plug): receiver pin 1 (OUT) to plug pin 1, pin 2 (GND) to plug pin 2, pin 3
     (VS, 3.3 V) to plug pin 3. Upside down, OUT is the leg on the left seen from the back: check which leg is which
     before soldering.
   - Turn the lead down behind the joints, into the band 121 to 128 above the underside of the case, so it does not bend
     against the lid. It goes to the **P4 Card**, connector **J604** (JST XH, 3 pins). Plug it in before that card goes
     into its slot.
3. Screen: peel the liner off its tape. The metal body is not in the middle of the glass: beside it there is 13.9 of glass
   on one side and 6.9 on the other. **Seen from the front, the 6.9 side goes to the right.** Only this way round does the
   screen fit the window and the notch. (If the picture then stands upside down, turn it in software.) Lower the glass
   into the pocket (0.2 of room all round) and press evenly all over the rim. Pressure and waiting time: as the tape's
   maker says (open).
4. From the back, through the window: plug the DSI ribbon cable and the 5 V lead into the screen. Check pin 1 to pin 1 of
   the ribbon cable with a meter before the first power-on. Both go to the P4 Card (DSI connector J603, 5 V connector
   J602); plug them in before the next card goes into its slot.
   **The 5 V lead: Plug this lead only into J602, never into J601; label it, and check + and - with a meter first.** J601 (power in) and J602 (5 V out to
   the screen) are the same 2-pin connector.
5. Continue with the tie rods and the walls as in the assembly guide. There are no screen clamps and no clamp screws.
6. Fit the bonding lead between points 8 and 9 (about 40 long with this panel, estimated). Point 9 is the M3 thread on
   the back of the panel at X35, Z10.

To take the screen out: take the panel off (tie rods), unplug the leads, warm the glass evenly to no more than 60 degrees
C, then push the glass out from the back through the 4 push-out holes with plastic rods, evenly. Never lever at the face.
Fit new tape.

## Inspection list (first part)

Nominal size and tolerance are from the drawing; they count after anodising.

| No. | Feature | Nominal | Tolerance | How |
|---|---|---|---|---|
| 1 | Glass pocket, width x height | 189.72 x 120.64 | +0.1/0 | calliper, at the middle of each side |
| 2 | Glass pocket depth | 1.0 | +0.05/0 | depth gauge, at 4 places |
| 3 | Screen window, width x height | 170.7 x 95.45 | +0.2/0 | calliper |
| 4 | Receiver pocket floor, from the front face | 3.1 | +0.05/0 | depth gauge through the lens opening |
| 5 | Lens opening | 4.6 x 7.8 | ISO 2768-m | calliper |
| 6 | Push-out holes (4) | diameter 4 | ISO 2768-m | pin gauge |
| 7 | Pins, diameter (all 10) | 5.0 | -0.02/-0.05 | micrometer |
| 8 | Pins, position | per STEP | ±0.05 | fit on one side wall, or a measuring machine |
| 9 | Keys, height (all 4) | 6.0 | -0.05/-0.10 | calliper |
| 10 | M4 threads (4) and M3 thread (1) | M4x0.7 depth 7, M3x0.5 depth 5 | standard (6H) | thread gauge; the thread must be bare metal |
| 11 | Overall size | 230 x 136 x 12 | ±0.5 | calliper |
