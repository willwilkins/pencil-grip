# test_v01
Status: tested
Based on: none (first test ring)
Dates (designed, printed, tested): designed 2026-11-05 (approx., SLDPRT modified 14:18); printed not recorded; tested not recorded

## Goal and changes
First test ring to check how a short Staedtler Noris pencil fits in a printed bore.
- Strong walls, no infill, no brim (from original notes).
- 4 walls thick.
- Pencil diameter assumed to be 7.25 mm (estimated by eye with a ruler).

## Settings (pencil, clearance, hole_comp, walls, height, print time, filament)
- pencil: 7.25 mm (by eye)
- clearance: not recorded
- hole_comp: not recorded
- walls: 4
- height: 20 layers (from the test_v02 notes, "height increased from 20 layers to 30 layers")
- print time: not recorded (no .gcode.3mf was saved; `pencil_grip_test_v1.1.3mf` is an unsliced Bambu Studio project)
- filament: not recorded

### From the SOLIDWORKS equations (read from the saved .SLDPRT, 2026-12-16)
Read from the equations stored in `pencil_grip_test_v1.SLDPRT` (opened read-only as raw bytes, not in SOLIDWORKS). These are the values in the saved part, which are not necessarily what was exported: compare with the measured block below.
- equation: bore = pencil_diameter - fit + hole_comp
- pencil_diameter 7.25 mm, fit 0.05 mm, hole_comp 0.15 mm, so the bore variable is 7.35 mm
- layer_height 0.16 mm, layer_count 20, test_height = layer_count x layer_height = 3.2 mm
- wall_line_count 4; base_thickness = layer_height x wall_line_count = 0.64 mm
- No sketch dimension is linked to "bore" in this part (there is no `"D1@Sketch1" = "bore"` equation, which test_v05 to test_v07 have). So changing the variables did not change the bore.
- Compared with the mesh: bore 7.35 mm, height 3.2 mm and floor 0.64 mm all match. The bore matches because the fixed dimension was set to this part's bore variable when it was entered (see the next line).
- Why the bore isn't linked: the bore dimension was entered as `bore`, without the leading `=`. SOLIDWORKS stored the variable's value at that moment (7.35 mm) as a plain number and created no link equation. That fixed 7.35 mm was carried forward into test_v02, test_v03 and test_v04, so none of their variable changes reached the bore. (The user, 2026-12-18.)

### Measured from the exported 3MF mesh (2026-12-16)
Measured by slicing the mesh in the SOLIDWORKS export (`pencil_grip_test_v1.3MF`, unit millimetre, no transform), opened read-only. This is the geometry that was exported, not the equation values above. Diameters are of the circle the mesh facets sit on; the flats between facets are about 0.02 mm smaller. The mesh only gives the bore, so it cannot split it into pencil, clearance and hole_comp.
- height: 3.20 mm (20 layers of 0.16 mm)
- bore: round, 7.35 mm
- outer: round, 10.71 mm
- wall: 1.68 mm (1.673 mm at the thinnest facet) = 4.0 line widths of 0.42 mm
- base: solid floor 0.64 mm thick. Test code "T1" is recessed 0.32 mm into the top of the floor (inside the ring), not cut through.
- Bambu Studio copy (`pencil_grip_test_v1.1.3mf`): the same mesh (258 vertices, 506 triangles, largest difference 0.0000002 mm), only moved to the plate centre (X 90, Y 90). No scaling. There is no G-code to compare.

## Result
From the "v1 issues" section of the test_v02 notes:
- too tight - stripping paint off the pencil
- couldn't see the test code on inside of base
- too short

## Next step
Carried out in test_v02: pencil diameter increased to 7.5 mm, height increased to 30 layers.

## Photos and videos (videos: local file name, or link once uploaded)
Photos: none yet (`photos/`).
Videos: not recorded.

## Original notes

From `tests/test_v1/design_log.md` (file modified 2026-11-05 16:21), copied unedited:

```text
# Design decision log
* use esplanade print/slicer settings - strong walls, no infill, no brim
* make 4 walls thick
* assume pencil diameter is 7.25mm (appearance from ruler measurement, by eye)
```
