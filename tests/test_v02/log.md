# test_v02
Status: tested
Based on: test_v01
Dates (designed, printed, tested): designed 2026-11-05 (approx., SLDPRT modified 15:06); printed not recorded; tested not recorded

## Goal and changes
Fix the test_v01 problems (too tight, too short).
- Pencil diameter increased from 7.25 mm to 7.5 mm.
- Height increased from 20 layers to 30 layers.

## Settings (pencil, clearance, hole_comp, walls, height, print time, filament)
- pencil: 7.5 mm
- clearance: not recorded (the test_v03 notes say "convert fit to a tolerance (-0.05 -> +0.1)")
- hole_comp: not recorded
- walls: not recorded
- height: 30 layers intended (notes), but the saved part and exported mesh have 20 layers (3.2 mm): see below
- print time: not recorded (no .gcode.3mf saved)
- filament: not recorded

### From the SOLIDWORKS equations (read from the saved .SLDPRT, 2026-12-16)
Read from the equations stored in `pencil_grip_test_v2.SLDPRT` (opened read-only as raw bytes, not in SOLIDWORKS). These are the values in the saved part, which are not necessarily what was exported: compare with the measured block below.
- equation: bore = pencil_diameter - fit + hole_comp
- pencil_diameter 7.5 mm, fit 0.05 mm, hole_comp 0.15 mm, so the bore variable is 7.6 mm
- layer_height 0.16 mm, layer_count 20, so test_height is 3.2 mm. The notes' "30 layers" is not in the equations either.
- wall_line_count 4; base_thickness = layer_height x 2 x wall_line_count = 1.28 mm
- No sketch dimension is linked to "bore" in this part (there is no `"D1@Sketch1" = "bore"` equation, which test_v05 to test_v07 have). So changing the variables did not change the bore.
- Compared with the mesh: the bore is 7.35 mm, not 7.6 mm. The height of 3.2 mm matches. The floor is 0.64 mm, not the 1.28 mm base_thickness.

### Measured from the exported 3MF mesh (2026-12-16)
Measured by slicing the mesh in the SOLIDWORKS export (`pencil_grip_test_v2.3MF`, unit millimetre, no transform), opened read-only. This is the geometry that was exported, not the equation values above. Diameters are of the circle the mesh facets sit on; the flats between facets are about 0.02 mm smaller. The mesh only gives the bore, so it cannot split it into pencil, clearance and hole_comp.
- height: 3.20 mm (20 layers of 0.16 mm). This is the same as test_v01: the 30 layers in the notes did not reach the exported model. This fits the test_v03 note "still short - same as before".
- bore: round, 7.35 mm. This is identical to test_v01, so the pencil change from 7.25 to 7.5 mm did not reach the exported model either.
- outer: round, 10.71 mm
- wall: 1.68 mm = 4.0 line widths
- base: floor 0.64 mm thick, with test code "T2" cut right through it.
- No sliced file was saved, so there is no G-code to compare.

## Result
From the "v2 issues" section of the test_v03 notes:
- too tight still
- realised that you need to be able to put the pencil in and take it back out,and that you can get grip even if there's some tolerance as it will angle and grip
- still short - same as before - check if height count was increased, then extrusion no. and double it again

## Next step
Carried out in test_v03: change the fit to a tolerance (-0.05 -> +0.1) and increase the height.

## Photos and videos (videos: local file name, or link once uploaded)
Photos: none yet (`photos/`).
Videos: not recorded.

## Original notes

From `tests/test_v2/log.txt.txt` (file modified 2026-11-05 16:21), copied unedited:

```text
v1 issues
- too tight - stripping paint off the pencil
- couldn't see the test code on inside of base
- too short

v2 modifications
- pencil diameter increased to 7.5mm from 7.25mm
- height increased from 20 layers to 30 layers
- 
```

`tests/test_v2/change_log.txt.txt` (file modified 2026-11-05 15:06) was empty.
