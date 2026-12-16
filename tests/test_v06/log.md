# test_v06
Status: printed (the planning chat says its results were not recorded)
Based on: test_v05
Dates (designed, printed, tested): designed 2026-11-05 (approx., SLDPRT modified 18:06); sliced 2026-11-05 18:10 (approx.); printed not recorded; tested not recorded

## Goal and changes
Fix the oversize bore in test_v05. The changes were not recorded (the "v6 changes" section of the notes is empty).

## Settings (pencil, clearance, hole_comp, walls, height, print time, filament)
- pencil: not recorded
- clearance: not recorded
- hole_comp: not recorded
- walls: not recorded
- height: not recorded
- print time: 13.9 min (Bambu Studio estimate, 831 s)
- filament: 0.66 g (Bambu Studio estimate)

### From the SOLIDWORKS equations (read from the saved .SLDPRT, 2026-12-16)
Read from the equations stored in `pencil_grip_test_v6.SLDPRT` (opened read-only as raw bytes, not in SOLIDWORKS). These are the values in the saved part, which are not necessarily what was exported: compare with the measured block below.
- equation: bore = pencil_diameter + clearance + hole_comp
- pencil_diameter 7.5 mm, clearance 0.05 mm, hole_comp 0 mm, so the bore variable is 7.55 mm
- layer_height 0.16 mm, layer_count 60, so test_height is 9.6 mm
- wall_line_count 4; base_thickness = layer_height x 2 x wall_line_count = 1.28 mm
- `"D1@Sketch1" = "bore"` (the bore dimension is linked to the variable)
- Compared with the mesh: bore 7.55 mm and height 9.6 mm match. The floor is 0.64 mm, not 1.28 mm.

### Measured from the exported 3MF mesh (2026-12-16)
Measured by slicing the mesh in the SOLIDWORKS export (`pencil_grip_test_v6.3MF`, unit millimetre, no transform), opened read-only. This is the geometry that was exported, not the equation values above. Diameters are of the circle the mesh facets sit on; the flats between facets are about 0.02 mm smaller. The mesh only gives the bore, so it cannot split it into pencil, clearance and hole_comp.
- height: 9.60 mm (60 layers of 0.16 mm)
- bore: round, 7.55 mm (0.20 mm smaller than test_v05)
- outer: round, 10.91 mm
- wall: 1.68 mm = 4.0 line widths
- base: floor 0.64 mm thick, with test code "T6" cut through it. The round counter inside the "6" is exported as a second, separate body.
- G-code check (`pencil_grip_test_v6.gcode.3mf`, G-code only): the footprint is 10.91 mm. The bore toolpath gives about 7.53 mm, which matches the mesh. There are 4 lines across the wall.

## Result
Not recorded.

## Next step
Not recorded.

## Photos and videos (videos: local file name, or link once uploaded)
Photos: none yet (`photos/`).
Videos: not recorded.

## Original notes

From `tests/test_v6/change_log.md.txt` (file modified 2026-11-05 18:01), copied unedited:

```text
v5 issues
- about 0.8-0.9 mm too large (clearance was +0.1mm, diameter 7.5 and hole_comp was 0.15mm)

v6 changes
- 
```
