# test_v05
Status: tested
Based on: not recorded
Dates (designed, printed, tested): designed 2026-11-05 (approx., SLDPRT modified 17:15); sliced 2026-11-05 17:16 (approx.); printed not recorded; tested by 2026-11-05 18:01 (approx., when the test_v06 notes recording the result were last modified)

## Goal and changes
Not recorded.

## Settings (pencil, clearance, hole_comp, walls, height, print time, filament)
These come from the test_v06 notes:
- pencil: 7.5 mm
- clearance: 0.1 mm
- hole_comp: 0.15 mm
- walls: not recorded
- height: not recorded
- print time: 14.0 min (Bambu Studio estimate, 838 s)
- filament: 0.68 g (Bambu Studio estimate)

### From the SOLIDWORKS equations (read from the saved .SLDPRT, 2026-12-16)
Read from the equations stored in `pencil_grip_test_v5.SLDPRT` (opened read-only as raw bytes, not in SOLIDWORKS). These are the values in the saved part, which are not necessarily what was exported: compare with the measured block below.
- equation: bore = pencil_diameter + clearance + hole_comp
- pencil_diameter 7.5 mm, clearance 0.1 mm, hole_comp 0.15 mm, so the bore variable is 7.75 mm
- layer_height 0.16 mm, layer_count 60, so test_height is 9.6 mm
- wall_line_count 4; base_thickness = layer_height x 2 x wall_line_count = 1.28 mm
- `"D1@Sketch1" = "bore"`: this is the first test part in which the bore sketch dimension is linked to the variable.
- Compared with the mesh: bore 7.75 mm and height 9.6 mm match. The floor is 0.64 mm, not 1.28 mm.

### Measured from the exported 3MF mesh (2026-12-16)
Measured by slicing the mesh in the SOLIDWORKS export (`pencil_grip_test_v5.3MF`, unit millimetre, no transform), opened read-only. This is the geometry that was exported, not the equation values above. Diameters are of the circle the mesh facets sit on; the flats between facets are about 0.02 mm smaller. The mesh only gives the bore, so it cannot split it into pencil, clearance and hole_comp.
- height: 9.60 mm (60 layers of 0.16 mm)
- bore: round, 7.75 mm. This matches the logged 7.5 + 0.1 + 0.15 exactly.
- outer: round, 11.11 mm
- wall: 1.68 mm = 4.0 line widths
- base: floor 0.64 mm thick, with test code "T5" cut through it.
- G-code check (`pencil_grip_test_v5.gcode.3mf`, G-code only): the footprint is 11.11 mm, so there is no scaling. The toolpath along the bore runs at a radius of 4.08 mm, which gives a bore of about 7.74 mm. There are 4 lines across the wall, and X-Y hole compensation is 0.
- So the exported model and the saved slice both have a 7.75 mm bore, not about 8.6 mm. The 0.8-0.9 mm oversize is not in these files. It is not known how the oversize was measured.

## Result
From the "v5 issues" section of the test_v06 notes:
- about 0.8-0.9 mm too large (clearance was +0.1mm, diameter 7.5 and hole_comp was 0.15mm)

Open question: these values should give a bore of 7.5 + 0.1 + 0.15 = 7.75 mm. On 5 Nov the bore dimension was found not to update when equation values changed, so the printed bore may not match these values. The test_v04 notes also mention clearance "0.1 -> 1mm". Check the v04 and v05 equations.

## Next step
Carried out in test_v06 (changes not recorded). Resolve the oversize question (backlog.md).

## Photos and videos (videos: local file name, or link once uploaded)
Photos: none yet (`photos/`).
Videos: not recorded.

## Original notes
No notes file existed in this folder.
