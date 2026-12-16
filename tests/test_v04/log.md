# test_v04
Status: designed (sliced; whether it was printed is not recorded)
Based on: test_v03
Dates (designed, printed, tested): designed 2026-11-05 (approx., SLDPRT modified 16:30); sliced 2026-11-05 16:33 (approx.); printed not recorded; tested not recorded

## Goal and changes
Fix the press fit in test_v03 by changing from a fit to a clearance.
- Bore equation changed to bore = pencil_diameter + clearance + hole_comp.
- The notes say "previously was 0.1 -> 1mm". It is not clear whether the clearance was set to 1 mm or 0.1 mm. This is an open question: see the test_v05 result and backlog.md.

## Settings (pencil, clearance, hole_comp, walls, height, print time, filament)
- pencil: not recorded
- clearance: not recorded (see "0.1 -> 1mm" above)
- hole_comp: not recorded
- walls: not recorded
- height: not recorded
- print time: 13.7 min (Bambu Studio estimate, 822 s)
- filament: 0.65 g (Bambu Studio estimate)

### From the SOLIDWORKS equations (read from the saved .SLDPRT, 2026-12-16)
Read from the equations stored in `pencil_grip_test_v4.SLDPRT` (opened read-only as raw bytes, not in SOLIDWORKS). These are the values in the saved part, which are not necessarily what was exported: compare with the measured block below.
- equation: bore = pencil_diameter + clearance + hole_comp
- pencil_diameter 7.5 mm, clearance 1 mm, hole_comp 0.15 mm, so the bore variable is 8.65 mm. This answers the "0.1 -> 1mm" question: the saved part has 1 mm.
- layer_height 0.16 mm, layer_count 60, so test_height is 9.6 mm
- wall_line_count 4; base_thickness = layer_height x 2 x wall_line_count = 1.28 mm
- No sketch dimension is linked to "bore" in this part (there is no `"D1@Sketch1" = "bore"` equation, which test_v05 to test_v07 have). So changing the variables did not change the bore.
- Compared with the mesh: the bore is 7.35 mm, not 8.65 mm, so the 1 mm clearance never reached the model. The height of 9.6 mm matches. The floor is 0.64 mm, not 1.28 mm.

### Measured from the exported 3MF mesh (2026-12-16)
Measured by slicing the mesh in the SOLIDWORKS export (`pencil_grip_test_v4.3MF`, unit millimetre, no transform), opened read-only. This is the geometry that was exported, not the equation values above. Diameters are of the circle the mesh facets sit on; the flats between facets are about 0.02 mm smaller. The mesh only gives the bore, so it cannot split it into pencil, clearance and hole_comp.
- height: 9.60 mm (60 layers of 0.16 mm)
- bore: round, 7.35 mm. This is identical to test_v03.
- outer: round, 10.71 mm
- wall: 1.68 mm = 4.0 line widths
- base: floor 0.64 mm thick, with test code "T4" cut through it. The triangle inside the "4" is exported as a second, separate body.
- G-code check (`pencil_grip_test_v4.gcode.3mf`, G-code only): the footprint is 10.71 mm, and the wall toolpaths are the same as test_v03's to 0.0001 mm. Only the code in the base differs.
- So the bore did not change from test_v03 to test_v04: whichever clearance was entered ("0.1" or "1 mm") did not reach the exported model, and the mesh alone cannot show which it was (the saved part has 1 mm: see above). For comparison, pencil 7.5 and hole_comp 0.15 would give 7.75 mm with a clearance of 0.1, or 8.65 mm with a clearance of 1 mm.

## Result
Not recorded. There are no notes in the test_v05 folder.

## Next step
Not recorded. Check the clearance value in the v04 equations in SOLIDWORKS (see the v05 oversize question in backlog.md).

## Photos and videos (videos: local file name, or link once uploaded)
Photos: none yet (`photos/`).
Videos: not recorded.

## Original notes

From `tests/test_v4/change_log.txt.txt` (file modified 2026-11-05 16:32), copied unedited:

```text
v2 issues
- too tight still (press fit)

changes
- change fit to clearance (previously was 0.1 -> 1mm, bore = pencil_diameter + clearance + hole_comp)
```
