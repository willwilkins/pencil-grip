# Print calibration log

Test prints used to calibrate the printer, so that the grips print cleanly and at the right size. This isn't a grip version, so it has no row in `results.csv`.

- **Printer:** Bambu Lab A1 mini, 0.4 mm nozzle, Textured PEI Plate
- **Filament:** Elegoo translucent PLA (box: 190-230 C), sliced with Bambu Studio's "Generic PLA" profile
- **Calipers:** Spurtar TVC0104M6 (0.02 mm graduations)

## Why
There are two reasons for these tests:

1. **Find out how far printed sizes are from the design (the ladder print).** The prototype bores printed 0.24 mm (design_v02) and 0.40 mm (design_v01) smaller than the 7.48 mm model. The grip's bore can't be chosen until that difference is known.
2. **Find the best temperature to reduce stringing (the temperature tower).** design_v01 and design_v02 were printed in a third-party filament, Elegoo translucent PLA. design_v02 strung so badly that a pencil couldn't go in until it was trimmed.
   - Bambu Studio's filament list had no entry the user could find for this PLA, so the prototypes were sliced with "Generic PLA", which prints at 220 C.
   - The user later saw that the packet recommends 190-230 C. 220 C is towards the top of that range, so a lower temperature may string less.

The all-in-one test supports both: it is a general check of the printer and a stringing baseline at 220 C.

**Approach:** change one thing at a time, so that each result has one possible cause.

## Summary

| Test | What it's for | Status | Result |
|---|---|---|---|
| 1. All-in-one test | Baseline at 220 C: stringing, tolerance, overhangs, bridging | Sliced; not recorded whether it was printed | not recorded |
| 2a. Temperature tower, first slice | Best temperature | Used by the user for the tower test | Not valid for choosing a temperature: 230 C throughout |
| 2b. Temperature tower, corrected | Best temperature | Printed (reported 2026-12-18) | Stringing falls steadily with temperature: significant at 210-230 C, very minor at 190 C. Layer strength not checked yet |
| 3. Tolerance test | General fit on this printer | Downloaded, not sliced | not recorded |
| 4. Ladder print | Bore size for the grip | Being modelled in SOLIDWORKS | not recorded |
| 5. Flow rate calibration | Right amount of plastic for this filament | Calibration 1 done; calibration 2 failed (filament jam) | Tile 0 chosen in calibration 1; not confirmed |

## 1. All-in-one test (baseline)
**What:** "All In One Calibration Test" by Little Mac Designs (MakerWorld). 0.20 mm layers, 2 walls, 15 % infill, 220 C.

**Why these settings:** 220 C matches the grips, so the stringing can be compared. X-Y hole, X-Y contour and elephant-foot compensation are all 0, because the error has to be measured before it can be corrected.

| Sliced file | Filament profile | Print time | Filament |
|---|---|---|---|
| `All_In_One_Printer_Test.gcode.3mf` | Bambu PLA Translucent (the designer's choice) | 1 h 31 min | 23.84 g |
| `All_In_One_Printer_Test_generic_pla_profile.gcode.3mf` | Generic PLA (same as the grips) | 1 h 29 min | 24.67 g |

**The two files differ by more than the filament.** The Generic PLA copy also lost the designer's changes to the process settings and went back to Bambu's standard values:

| Setting | Designer's file | Generic PLA copy |
|---|---|---|
| Wall generator | Arachne | Classic |
| Detect thin walls | on | off |
| Seam position | back | aligned |
| Infill pattern | cubic | grid |
| Brim gap | 0.02 mm | 0.1 mm |
| Overhang speeds (2/4, 3/4) | 20, 20 mm/s | 50, 30 mm/s |

Overhangs, thin details and brim removal may therefore not match the designer's photos. Temperature is 220 C in both.

**Limits:** the grips use 0.16 mm layers, more walls and 100 % infill, so this test shows general print quality, not the bore size to use.

**Result:** not recorded. To fill in: which file was printed, stringing, which tolerance gaps or pins came free, overhangs, bridging.

## 2. Temperature tower
**What:** "Tower Temp / Temperature Tower Test" by 3DinPlastic (MakerWorld). Nine blocks, 230 C at the bottom to 190 C at the top, in 5 C steps. 0.20 mm layers, 2 walls, 15 % infill. Estimated 1 h 18 min, 16.67 g.

**Why:** one print shows the stringing at nine temperatures. Use the lowest one that still prints well.

### 2a. First slice: 230 C throughout
The temperature view in Bambu Studio showed one colour. The G-code confirmed it: 230 C was set before the first layer and nothing changed it until the hotend was turned off at the end.

**Cause:** the designer's description says MakerWorld doesn't allow uploads that contain custom G-code, so the temperature changes have to be added by hand. An untouched copy of the download was also 230 C throughout.

**Ruled out:** deleting the three spare filaments. The tower only uses one.

**The modified filament settings came with the download.** 230 C (nozzle) and 60 C (cool plate) are saved in the designer's project, under a Generic PLA profile for the Bambu P1P. 230 C is deliberate: it is the tower's starting temperature.

**What the print shows:** 230 C in every block, whatever the label says. Its stringing: not recorded.

### 2b. Corrected slice
Custom G-code was added in Preview (right-click the **+** on the layer slider):

| Layer | Height | Command |
|---|---|---|
| 1 | 0.2 mm | none (starts at 230 C) |
| 44 | 8.8 mm | `M104 S225` |
| 84 | 16.8 mm | `M104 S220` |
| 124 | 24.8 mm | `M104 S215` |
| 164 | 32.8 mm | `M104 S210` |
| 204 | 40.8 mm | `M104 S205` |
| 244 | 48.8 mm | `M104 S200` |
| 284 | 56.8 mm | `M104 S195` |
| 324 | 64.8 mm | `M104 S190` |

**Checked:** all eight commands are at the right layers in `Tower_Temp_PLA_230-190ºC(3).gcode.3mf` (2026-12-18).

The screenshot shows the corrected slice. Its legend (230, 226, 221...) is an evenly spaced colour scale, not the temperatures that were set.

![Temperature view of the corrected tower](image-1797629965869.png)

**Result (user, 2026-12-18):** printed. The cooler the block, the less it strung, and 190 C was the best. At 220 C, the temperature used for the grips, stringing was significant, so temperature is a real part of the cause. Still to fill in: surface, overhangs, and whether the layers hold together.

**Before choosing 190 C:** it is the bottom of the filament's range, so check for weak layers (try to snap the block), gaps or thin lines, and a rough surface.

| Temperature | Stringing | Other notes |
|---|---|---|
| 230 C | significant | |
| 225 C | significant | |
| 220 C (grips so far) | significant | |
| 215 C | significant | |
| 210 C | significant | |
| 205 C | noticeable | |
| 200 C | noticeable | |
| 195 C | definitely visible, but not too bad | |
| 190 C | very minor, very difficult to see | seemed to perform well |

**Best temperature:** not settled. 190 C is best for stringing, with 195 C next. The choice depends on the snap test.

## 3. Tolerance test
"Test de tolerancias" by UbePrint3D (MakerWorld), `Test_de_tolerancia.3mf`. Downloaded but not sliced. Whether it will be used: not recorded.

## 4. Ladder print
**What:** a row of round holes from about 7.0 to 8.0 mm, designed by the user in SOLIDWORKS.

**Why:** printed with the grip's own settings, it gives both the printed-minus-designed difference and the hole that takes the pencil with a light push.

**Result:** not recorded. Correct the hole size in one place only: `hole_comp` in SOLIDWORKS or X-Y hole compensation in Bambu Studio, not both.

## 5. Flow rate calibration
**What:** Bambu Studio's manual flow rate calibration (2026-12-18). Calibration 1 uses 5 % steps; calibration 2 uses 1 % steps.

**Conditions:** the temperature hadn't been changed to 190 C when it was started. The user had dried the filament at 50 C the night before. The printer repeatedly reported the filament as stuck.

**Calibration 1:** tiles 0 and -5 were the smoothest and very hard to tell apart, with no gaps on either. The user first chose the midpoint (about 0.956), then judged 0 marginally smoother and selected 0. That keeps the profile's own flow ratio (0.98 if it was Generic PLA's).

**Calibration 2:** failed. The user noticed that nothing was coming out of the extruder.

**To do:** repeat calibration 2 at 190 C once the jam is cleared. Calibration 1 may also have been affected by the sticking filament.

## 6. Filament jam (open: deal with this first)
**What happened:** after the "filament stuck" messages, nothing came out during calibration 2. When the user tried to unload, neither the filament nor the PTFE tube would pull out.

**Cause:** not known. The user thinks the spool is wound tightly and is struggling to unwind, not that the turns were bonded together by drying. A blocked nozzle or a problem at the extruder gears hasn't been ruled out.

**Status:** left as it is. No more prints until it is cleared.

## Files
The downloaded models and the slices made from them are kept locally and ignored by git, because this repo is public and they are other people's work:

| Model | Designer | Licence | MakerWorld design ID |
|---|---|---|---|
| All In One Calibration Test | Little Mac Designs | Standard Digital File License | USf789c814232ce9 |
| Tower Temp / Temperature Tower Test | 3DinPlastic | Standard Digital File License | US3eb5e1d52808d8 |
| Test de tolerancias | UbePrint3D | BY-NC | US182ca9ee0a9074 |

Git ignores `.3mf` files directly inside `print_calibration/`. Put the user's own ladder print in a subfolder (for example `print_calibration/ladder/`) so that it is tracked.
