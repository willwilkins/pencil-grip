# test_v03
Status: tested
Based on: test_v02
Dates (designed, printed, tested): designed 2026-11-05 (approx., SLDPRT modified 16:06); sliced 2026-11-05 16:10 (approx.); printed not recorded; tested not recorded

## Goal and changes
Stop the pencil being a tight fit, so it can go in and come back out, and make the ring taller.
- Fit converted to a tolerance: -0.05 -> +0.1.
- Height increased (new value not recorded).

## Settings (pencil, clearance, hole_comp, walls, height, print time, filament)
- pencil: not recorded
- clearance: +0.1 mm (recorded as a "tolerance"; the bore equation at this point was pencil - fit + hole_comp)
- hole_comp: not recorded
- walls: not recorded
- height: increased from 30 layers (new value not recorded)
- print time: 13.7 min (Bambu Studio estimate, 821 s)
- filament: 0.65 g (Bambu Studio estimate)

### From the SOLIDWORKS equations (read from the saved .SLDPRT, 2026-12-16)
Read from the equations stored in `pencil_grip_test_v3.SLDPRT` (opened read-only as raw bytes, not in SOLIDWORKS). These are the values in the saved part, which are not necessarily what was exported: compare with the measured block below.
- equation: bore = pencil_diameter - fit + hole_comp
- pencil_diameter 7.5 mm, fit -0.1 mm, hole_comp 0.15 mm, so the bore variable is 7.75 mm. (The negative fit adds 0.1 mm, which is the "+0.1" in the notes.)
- layer_height 0.16 mm, layer_count 60, so test_height is 9.6 mm
- wall_line_count 4; base_thickness = layer_height x 2 x wall_line_count = 1.28 mm
- No sketch dimension is linked to "bore" in this part (there is no `"D1@Sketch1" = "bore"` equation, which test_v05 to test_v07 have). So changing the variables did not change the bore.
- Compared with the mesh: the bore is 7.35 mm, not 7.75 mm. The height of 9.6 mm matches. The floor is 0.64 mm, not 1.28 mm.

### Measured from the exported 3MF mesh (2026-12-16)
Measured by slicing the mesh in the SOLIDWORKS export (`pencil_grip_test_v3.3MF`, unit millimetre, no transform), opened read-only. This is the geometry that was exported, not the equation values above. Diameters are of the circle the mesh facets sit on; the flats between facets are about 0.02 mm smaller. The mesh only gives the bore, so it cannot split it into pencil, clearance and hole_comp.
- height: 9.60 mm (60 layers of 0.16 mm)
- bore: round, 7.35 mm. This is unchanged since test_v01, so the fit change (-0.05 -> +0.1) did not reach the exported model.
- outer: round, 10.71 mm
- wall: 1.68 mm = 4.0 line widths
- base: floor 0.64 mm thick, with test code "T3" cut through it.
- G-code check (`pencil_grip_test_v3_sliced.gcode.3mf` holds G-code only, no mesh): the footprint is 10.71 mm, so there is no scaling. The toolpath along the bore runs at a radius of 3.87-3.88 mm, which gives a bore of about 7.33-7.34 mm once half the 0.42 mm line is taken off. This matches the mesh. Bambu Studio prints 4 lines across the wall (outer wall 0.42 mm, two inner walls of about 0.47 mm, outer wall 0.42 mm), although its wall loops setting is 6. Its X-Y hole and contour compensation are both 0.

## Result
From the test_v04 notes. That section is headed "v2 issues", but it sits in the v4 folder and every other folder records the previous version's issues, so it has been filed here as the test_v03 result:
- too tight still (press fit)

## Next step
Carried out in test_v04: change the fit to a clearance, with bore = pencil_diameter + clearance + hole_comp.

## Photos and videos (videos: local file name, or link once uploaded)
Photos: none yet (`photos/`).
Videos: not recorded.

## Original notes

From `tests/test_v3/change_log.txt.txt` (file modified 2026-11-05 16:21), copied unedited:

```text
v2 issues
- too tight still
- realised that you need to be able to put the pencil in and take it back out,and that you can get grip even if there's some tolerance as it will angle and grip
- still short - same as before - check if height count was increased, then extrusion no. and double it again

changes
- convert fit to a tolerance (-0.05 -> +0.1)
- increase height
```
