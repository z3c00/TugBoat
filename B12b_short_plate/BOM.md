# TugBoat B12b (short plate)

One spool feeder module per spool: compact, telescoping buffer, filament switch before the gears. BOM for 1 module and 6 modules.

Layout: inlet ECAS04 → filament switch (runout + autoload) → Sherpa Mini → housing (buffer slide under a sight window) → PTFE to the head.
Size: about **56.4 × 119.1 × 48 mm** (W × L × D; B10b was 130.6 long). The Sherpa tension knob sticks out 1.1 mm on the -X side. Buffer stroke 30 mm, 25 mm between the two switch triggers. The slide sticks out of the top by 0–30 mm (15 mm at rest).
B10: the Sherpa Mini rear housing is built into our housing. The Sherpa core sits flat on the plate (full seat, no gap), the motor sits in a pocket in the plate back (body + both ears), and only the pinion comes out into the Sherpa. The EBB36 sits behind the buffer, and one back cover encloses the motor + EBB.
B10b: thinner walls (cover 1.6 mm, the solid block left of the slide is hollow under the lid). The width is now set by the EBB36 connectors and the motor ears. The cover has exactly the same outline as the housing back (flush, same R4 corners). Printed parts: about 119 cm³ instead of 152 (−22 %).
B12: the Sherpa Mini is turned 180°: filament enters at its round-boss side and leaves at the flat side, which sits **flush on the buffer housing floor** (no free filament between them). The inlet cap sits right under the Sherpa, so the module is 11.5 mm shorter. The filament switch is now on the +X side of the inlet (the idler arm hangs on the -X side). A light spring gives the buffer a small constant push. The raised Sherpa seat on the plate has exactly the outline of the Sherpa front body (flush, never wider), like the stock rear half it replaces. All Sherpa screws land as on the stock rear housing (see the screw table). At every parting line (housing/lid, housing/back cover) both parts have the same outline and the same R4 corners, and the joint edges are sharp on both sides (no rounding, no reveal groove), so the surfaces read as one body with only a hairline seam and no step. Use the slicer elephant-foot compensation for the bed-side edges. Only exposed outer edges are rounded: R4 vertical corners, the plate front-face edge (r1, also round the R2 blends at the inlet cap), the inlet cap front (r1), the lid front (r1.5) and the back cover back (r1.5). Variant **short plate**: the plate and the back cover end just under the round motor (47.5 mm from the Sherpa top, 9 mm shorter than B12); only the inlet cap (ECAS + switch) continues below, with R2 blends. Same overall length 119.1. Printed parts: about 105 cm³ (B10b 119).
Look: one silhouette, R4 corners, flat back (the cover runs the full height), clean front: the lid is held by magnets, no screws. Anthracite housing + covers, orange lid + slide (or everything orange).
Logo: "TugBoat" engraved 0.6 mm into the lid, filled **black**. The tug icon is a **white light window**: 0.6 mm (3 layers) of natural/white ABS flush with the lid face, the lid is cut through under it, and a status LED in the housing lights it from behind (see Status LED). Or print the lid alone in one color (no light window).

## How the buffer works
- **Fixed:** one PTFE from the Sherpa outlet bore (50 mm, from 7.5 mm inside the Sherpa), pressed through the 2.5 mm housing floor. It goes into the slide's Ø4.4 bore (telescope, sliding fit for 4.0 PTFE): 10 mm engaged at the top stop, 40 mm at the bottom stop.
- **Moves:** the slide (60 × 12 × 18.5 mm), together with the ECAS04 in its top and the PTFE to the head. Its top end leaves the housing through a close-fitting slot.
- **Guide:** the slide's back edges are chamfered 45° and sit in a matching V channel (0.35 mm clearance). The lid edges (2 mm) hold the front.
- **Captive slide:** a key on the slide back (at the V tip, 3.6 mm wide, dovetail end) runs in a groove behind the V channel, 0.35 mm clearance all round, so it only touches if the slide is pulled forward. With the lid off, the slide cannot fall out forward. Bottom stop = the cavity floor; top stop = the key hits an M3x25 screw that crosses the groove (screwed in from the -X side, head sunk 5 mm). The fixed PTFE inside the bore also guides it. At the top stop 30 mm of slide is still in the channel (2.5 × its width).
- **What moves it:** the PTFE to the head is fixed at the head end and free to slide through the top of the housing.
  - The head pulls more than the feeder gives: the filament is in tension, the tube is pushed back into the housing, and the slide goes **down**.
  - The feeder gives more than the head takes: the filament is in compression, the tube is pulled out, and the slide goes **up**.
  - The tube needs its normal curve to the head; a dead-straight tube gives almost no force.
- **Assist spring (B12):** a light compression spring in a groove left of the slide pushes the slide **down** (toward the lower / trailing switch). The feeder keeps feeding until the filament compression lifts the slide to the upper (advance) switch. Forces: 0.33 N at the bottom stop, 0.5 N at the trailing trigger, 1.2 N at rest, 2.0 N at the advance trigger, 2.1 N at the top stop: far too weak to buckle the filament or to press the switches by itself (only the rib does that). It sits on a lug at the slide bottom; the upper end rests on an M3x16 BHCS screwed in from the front (under the lid, self-tapping into a Ø2.5 pilot). Spring length 50.5 mm at the bottom stop, 20.5 mm at the top stop (solid length 11.2 mm).
- **Stroke:** 30 mm from stop to stop (bottom stop = cavity floor, top stop = the key on the M3x25 stop screw). The switches trip 2.5 mm before each stop, so 25 mm lie between the triggers.
- **Switches:** a rib on the slide side presses the lower or the upper D2F-L.
  - Both switches have the lever hinge toward the centre and the tip outward: the rib meets the low hinge end first and rides up the lever (30° ramps, rounded top), so it never catches, in either direction.
  - At rest the lever tips are 2.2 mm off the slide; only the rib touches them, from about ±10.5 mm.
  - Checked in CAD with the levers rotated: lever tip 1.8 mm above the switch body at ±12.5 (Omron OP 6.8 mm from the hole axis = 1.8 above the body), 1.3 mm at the ±15 stops (0.5 past OP; the D2F-L allows ≥0.55 mm overtravel). The rib top is flat, so the slide stops push no further: the switch cannot be crushed.
  - The D2F-L OP tolerance is ±1.5 mm, so on a real switch the trigger point can move a few mm. If one never triggers, bend its lever slightly toward the slide.
  - Klipper/AFC: lower switch = **trailing** (feed faster), upper switch = **advance** (feed slower/stop).
  - Check the direction on the first test; if it is reversed, just swap the two pins in the config.
- **Filament inside:** between the fixed tube end and the outgoing tube the filament runs in the Ø4.4 bore. Fine for PLA/PETG/ABS. Not meant for soft TPU.

## Filament switch (runout + autoload)
- It sits in the inlet cap, ~20 mm before the Sherpa gears: inlet ECAS04 → 13.5 mm of bare filament past the D2F-L lever (switch body on the +X side) → 15.5 mm PTFE stub into the Sherpa inlet bore.
- Autoload: push filament in by hand. When the switch trips, the feeder turns and the gears grab the filament. It then pushes until the filament reaches the head and the buffer slide reaches its switch, and stops. Runout: the same switch opens when the filament end passes.
- Klipper/AFC: use it as the lane's prep/load sensor on a free EBB36 input.
- **Wires (all hidden, no sharp edges, nothing crosses the slide, the gears or the motor):**
  - Filament switch: solder 2 wires on the pins (heatshrink). Push them down the 4 × 3.4 mm channel at the bottom of the pin pocket, along the closed channel inside the plate under the motor, up beside the motor and out of the plate back (above the lower-right cover screw). Inside the cover they go straight up the +X side channel (behind the right motor ear) to the EBB36's lower-right connectors. The channel walls are part of the cover; the housing back closes the channel.
  - Buffer switches: lay the wires in the open channel along the +X side (the lid closes it), down the 3 × 4 mm hole into the back, which comes out right next to the EBB36's lower-right connectors.
  - Motor: cable about 10 cm (the motor is now lower, under the Sherpa) from the motor up to the EBB36's bottom motor connector.
  - CAN: the CAN/power plug at the top of the EBB36 goes up through the slot in the cover top.
  - Assembly: lay the wires in the cover channels before you close the cover.
- If the filament catches on the lever or the lever feels too stiff when pushing by hand: round the lever tip slightly, or open the channel at the lever to ~2.4 mm.

## Files
- `STL/`: printed parts (file names end with the quantity for one module).
- `STL/TugBoat_lid_3color.3mf`: the lid as ONE object with its parts already in place: "lid (orange)" + "lid porthole 1/2 (orange)" (the two porthole dots, orange islands in the white icon), "text (black)", "boat icon (white)". Open it in OrcaSlicer / Bambu Studio and give each part its filament.
- `STL/TugBoat_led_test_coupon_2color.3mf`: 20 × 20 × 4 mm orange frame with a Ø10 white window of exactly 3 layers (0.6 mm), printed like the lid (window on the bed), and the same LED stack as the lid: 5.4 mm square LED pocket down to the white, R/C clearance, Ø10.4 seat for the LED board. Print it first, drop the lit LED board in (LED down) and see how much light comes through with your filament.
- `TugBoat B12b short plate (without Sherpa).step`: the assembly without the Sherpa Mini.

## Printed parts (no supports)
| Part | 1 module | 6 modules | Print |
|---|---:|---:|---|
| TugBoat_housing.stl (plate with the Sherpa rear housing built in: flat Sherpa seat, 50T gear pocket, MR85 bearing seat, motor pocket with both ears in the back + inlet cap + housing with V channel, key groove, spring groove (45° roof), 4 magnet pockets + 2 locating pins in front), anthracite | 1 | 6 | back face down. The motor face (2 mm above the bed) prints as a round bridge, Ø37: no supports, turn on thick bridges if your slicer sags |
| TugBoat_lid.stl (4 mm lid, narrow sight window, 4 magnet pockets + 2 pin holes in the back, name engraved 0.6 mm, icon window cut through), orange | 1 | 6 | **outer face on the bed**, 0.2 mm layers (best: use the 3-color 3MF) |
| TugBoat_lid_text.stl (name fill), black | 1 | 6 | with the lid, layers 1-3 |
| TugBoat_lid_boat_icon.stl (icon light window, 0.6 mm), natural/white ABS | 1 | 6 | with the lid, **layers 1-3 only** (0.2 mm layers). The icon parts are held by side bonding to the orange; the narrowest stripe is 1.2 mm |
| TugBoat_led_test_coupon_2color.3mf (light test, optional) | 1 | 1 | window face on the bed, 0.2 mm layers |
| TugBoat_slide.stl (buffer slide with the switch rib, the back key and the spring lug), orange | 1 | 6 | upright, ECAS end up (key, rib and lug then print vertical, no overhang) |
| TugBoat_stop_screw_plug.stl (Ø6.7 × 3.2 press-fit plug over the side stop screw head), anthracite | 1 | 6 | flat |
| TugBoat_EBB36_cover.stl (full-height back cover over the motor + EBB36, flat back, wire channel walls inside, CAN slot at the top, rounded vents behind the motor and the EBB36), anthracite | 1 | 6 | back face down |
| TugBoat_EBB36_spacer_1mm.stl (1 mm washer), anthracite | 2 | 12 | flat |
| TugBoat_ECAS04_test_coupon.stl (print it first, check the ECAS04 fit) | 1 | 1 | flat |
| Sherpa Mini (Annex): housing_core, housing_front, idler_arm_long (**not** housing_rear_nema14: it is part of TugBoat_housing) | 1 set | 6 sets | as in the Annex instructions |

## Sherpa Mini screws: where each one goes now
| Screw (kit) | Qty | Goes through | Threads into |
|---|---:|---|---|
| M3x16 BHCS | 2 | Sherpa core (top corners) | M3x5x4 heat inserts in the plate front (5 mm engaged; the hole goes 0.8 mm deeper than the screw tip) |
| M3x12 BHCS | 2 | core arms (left hole under the tension spring, right oval slot) + 7 mm plate | the motor ear threads (same stack as on the stock rear housing) |
| M3x8 BHCS | 2 | housing_front | the kit inserts in the core (unchanged) |
| Tension thumbscrew | 1 | core side wall + spring | the kit insert in the idler arm (unchanged) |
| Idler pin | 1 | core / idler arm | rests on the plate seat (no hole under it), as on the stock rear half |

## Bought parts
| Part | 1 module | 6 modules | Notes |
|---|---:|---:|---|
| Sherpa Mini kit | 1 | 6 | you have it |
| NEMA14 round 36 mm (pancake or LDO), 10T pinion | 1 | 6 | the back cover fits a motor body up to ~24.5 mm long (mounting face to back), e.g. LDO round NEMA14 |
| BTT EBB36 CAN | 1 | 6 | behind the buffer, on 2 heat inserts in the housing back + 1 mm spacers. Modelled from the BTT "1.4 Product Size" drawing: 51.4 mm across the ears, round top, connectors on the edges (top-left / top-right at 45°, top centre, along the bottom), 9 mm high; measure your board version |
| WS2812B RGB LED, 5050 on a **10 mm round PCB** (5 V, LED 5 × 5 × 1.6 in the centre, 0603 R + C beside it, pads 5V / GND / DIN / DOUT on the back; sold as "WS2812B 10 mm round module / heatsink board") | 1 | 6 | status LED in the boat icon. Modelled for Ø10.0 × 1.6 mm PCB: measure yours (thinner PCB = LED sits further from the icon, still works). DOUT unused |
| 3-wire lead, 26-28 AWG silicone, ~200 mm + 3-pin plug for the EBB36 RGB port | 1 | 6 | 5V / GND / DIN, soldered to the LED pads |
| D2F-L microswitch | 3 | 18 | 1 filament switch in the inlet cap (runout + autoload) + 2 buffer |
| M2x10 self-tapping screw | 6 | 36 | 2 per switch |
| Bondtech ECAS04 | 2 | 12 | inlet cap + slide top. Pocket modelled Ø8.7 × 8 + 0.5 mm lead-in (ECAS04 measured 8.8; ABS prints the hole ~8.45 = press fit). Check it with the coupon first |
| PTFE 4×2: 15.5 mm (inlet cap → Sherpa inlet bore) + 50 mm (Sherpa outlet → into the slide, telescopes) | 1+1 | 6+6 | cut square, deburr |
| Compression spring, stainless, wire 0.35 mm, OD 4.5 mm, free length ~56 mm (~30 active coils, rate ≈0.06 N/mm) | 1 | 6 | assist spring. Easiest: a long spring 0.3–0.35 × 4–4.5 × 300 mm, cut to 56 mm (wire 0.3 → about half the force, also fine). OD must stay ≤ 4.6 mm (groove 5 mm) |
| PTFE 4×2 spool → feeder and feeder → head | as needed | | the head end must be fixed (ECAS on the head) |
| Heat insert M3x5x4 | 9 | 54 | 2 Sherpa core (plate front), 2 EBB36 + 4 cover (back), 1 slide stop (-X side) |
| M3x16 BHCS ISO 7380 (Sherpa kit) | 2 | 12 | Sherpa core → inserts in the plate front (the kit screws, same place as on the stock rear housing) |
| M3x12 BHCS ISO 7380 (Sherpa kit) | 2 | 12 | through the Sherpa core arms (left: the hole under the tension spring, right: the oval slot), through the 7 mm plate (Ø3.4), into the motor ear threads: exactly the stock Sherpa Mini motor fixing. They clamp Sherpa + plate + motor together |
| M3x6 BHCS ISO 7380 | 2 | 12 | EBB36 |
| M3x16 BHCS ISO 7380 | 1 | 6 | spring stop, from the front under the lid (self-tapping into the plastic, no insert) |
| M3x25 countersunk ISO 10642 | 4 | 24 | back cover (heads sunk 2 mm in the lugs) |
| M3x25 BHCS ISO 7380 | 1 | 6 | slide stop, from the -X side through the key groove |
| Magnet 6 × 3 mm (N52 or N35) | 8 | 48 | lid: 4 in the housing front, 4 in the lid back. Glue them in (CA) or press. **Polarity:** mark one face of every magnet with a marker; all housing magnets marked side OUT, all lid magnets marked side IN (toward the housing) so each pair attracts. Check before the glue sets |
| 4-wire CAN cable | 1 piece | 6 pieces | daisy chain, 120 Ω only on the last module |

No rods are needed; the only spring is the light assist spring.

Mounting on the printer: undecided. The 4 cover M3x25 screws can be swapped for longer ones to go through a bracket.

## Assembly order (one module)
1. Heat inserts: 2 in the plate front (Sherpa core screws), 4 + 2 in the back (cover, EBB36), 1 in the -X side (slide stop). Glue the 4 housing magnets (marked side out).
2. Slide in from the top: push the slide down through the top slot, key in the groove, lug in the spring groove, until it sits on the floor.
3. M3x25 stop screw from the -X side, through the groove: the slide is now captive. Press the plug over its head.
3b. Drop the spring into the groove from the top (onto the lug) and screw the M3x16 spring stop in from the front.
4. Buffer switches into their pockets from the front (M2x10), wires in the +X channel and down into the back.
5. Filament switch into the inlet cap, wires down the cap channel and out of the plate back.
6. Motor into its pocket from the back (both ears in their recesses, pinion through the plate). Hold it there (or tape it) until step 7.
7. Sherpa Mini from the front, **turned so its flat outlet side faces the buffer** (round inlet boss down, toward the inlet cap; tension knob on the -X side): rear MR85 bearing into its seat in the plate, 50T gear (it meshes with the pinion), then housing_core / front / idler as in the kit, 2× M3x16 (kit) into the front inserts, and 2× M3x12 (kit) through the core arms and the plate into the motor ears (as on the stock Sherpa). Set the gear mesh with the right-hand slot before tightening.
8. EBB36 on the two 1 mm spacers, 2× M3x6. Connect the switches + motor, lay the wires in the cover channels, CAN plug up through the top slot, cover on (4× M3x25 countersunk).
8b. Status LED (before step 8): solder the 3 wires to the back pads (5V, GND, DIN), keep the joints flat. Feed the wires down the hole behind the LED seat, through the channel into the back pocket and out under the lower edge of the EBB36. Press the board into the round seat on the housing front, LED facing out (2 small crush ribs hold it, no glue). Plug the lead into the EBB36 RGB port. When the lid goes on, the LED goes into its pocket in the lid.
9. Lid: glue the 4 lid magnets (marked side in), let them set, then put the lid on: the 2 pins locate it, it only comes off by pulling straight forward.

## Status LED
- One WS2812B 5050 on a 10 mm round board, sitting in a Ø10.4 seat in a small boss on the housing front (ledge under the board rim, solder room behind it, 2 crush ribs). The LED body goes INTO a 5.4 mm square pocket (0.2 mm per side, 0.4 mm lead-in chamfer) in the lid back at the centre of the boat, so the LED top is 0.35 mm behind the 0.6 mm white icon. No diffuser: the white icon diffuses the light. Around it the lid has a Ø13.2 recess over the boss (0.2 mm clearance) and a Ø9.4 × 0.8 clearance for the R/C. The lid has no wires and lifts straight off.
- The 3 wires run in a closed channel to the back pocket and come out under the lower edge of the EBB36 (no sharp edges, nothing near the slide, the spring or the gears).
- Klipper (EBB36 v1.1/v1.2: RGB pin PD3; check your board's pinout):
```
[neopixel tugboat_led]
pin: EBBCan:PD3
chain_count: 1
color_order: GRB
initial_RED: 0.0
initial_GREEN: 0.2
initial_BLUE: 0.0
```
  Example use: green = ready, blue = loading, red = runout / error (SET_LED LED=tugboat_led RED=1 GREEN=0 BLUE=0).

## Material: ABS
- Everything prints in ABS (enclosure recommended). Icon: **natural (uncolored) ABS** lets the most light through; white ABS works but is dimmer. Check with the LED test coupon first.
- Shrink (~0.5-0.7 %): set the filament shrinkage compensation in the slicer (OrcaSlicer / Bambu Studio: Filament → Shrinkage XY ≈ 100.6 %) so all fits stay as modelled. Fits checked for ABS:
  - Motor pocket (0.3 mm clearance on Ø36.5): the tightest fit. Without shrink compensation it drops to ~0.05 mm per side: use the compensation or sand the pocket lightly.
  - Magnet pockets Ø6.2 for 6 mm magnets: fine (glue or press). MR85 seat Ø8.2 (= stock Sherpa rear housing, light fit; the Sherpa core holds the bearing): fine.
  - ECAS04 pockets: print the ECAS04 test coupon first (same as before).
  - Slide V channel / key groove (0.35 mm): unchanged by uniform shrink (both parts shrink together); sand lightly if it prints fat.
  - Heat inserts: fine in ABS (heat-set as usual). LED board: Ø10.4 seat + 2 crush ribs (0.1 mm), fine in ABS.
  - Locating pins Ø3.0 in Ø3.4 holes: fine.

## To check
- ECAS04 pocket: print the coupon first.
- Sherpa seat: check that the 50T gear turns freely and the MR85 (5×8×2.5, from the Sherpa kit) goes into its seat (Ø8.2 × 2.35, same as the stock rear housing; Ø6.6 relief behind it for the inner ring). The motor pocket has 0.3 mm clearance; the motor must drop in by hand.
- Motor cooling: only 2 mm of the motor is in the plate. The rest sits in the cover, behind the vent slots.
- Slide: it must move freely by hand over the whole stroke. The V clearance is 0.35 mm; PETG/ABS often print a bit fat, so test-fit and lightly sand the V faces if needed (or use a small negative XY compensation).
- Configure each module as an AFC lane in Klipper: `extruder_stepper` on the EBB36, the runout sensor, and the 2 buffer switches.
