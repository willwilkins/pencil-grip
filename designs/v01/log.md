# design_v01 (prototype v01)
Status: tested
Based on: not recorded
Dates (designed, printed, tested): designed 2026-11-05 (approx., SLDPRT modified 19:48); sliced 2026-11-05 19:54 (approx.); printed not recorded; tested not recorded

## Goal and changes
First full-length prototype grip. The design details were not recorded.

## Settings (pencil, clearance, hole_comp, walls, height, print time, filament)
- pencil: not recorded
- clearance: not recorded
- hole_comp: not recorded
- walls: not recorded
- height: not recorded
- print time: 91.3 min (Bambu Studio estimate, 5475 s; the notes say 1.5 h)
- filament: 8.04 g (Bambu Studio estimate)

### From the SOLIDWORKS equations (read from the saved .SLDPRT, 2026-12-16)
Read from the equations stored in `pencil_grip_v1.SLDPRT` (opened read-only as raw bytes, not in SOLIDWORKS). These are the values in the saved part, which are not necessarily what was exported: compare with the measured block below.
- equation: bore = pencil_diameter + clearance + hole_comp
- pencil_diameter 7.5 mm, clearance -0.02 mm, hole_comp 0 mm, so the bore variable is 7.48 mm
- layer_height 0.16 mm, wall_line_count 4, grip length 100 mm (drives Boss-Extrude1), bore_depth 40 mm
- text_layer_depth 4, and an equation "D1" = layer_height x text_layer_depth (0.64 mm)
- Fillet1 and Chamfer1 = wall_thickness / 2
- I found no equation that links a sketch dimension to "bore" in this part.
- Compared with the mesh: bore 7.48 mm, length 100 mm and bore depth 40 mm match. The code in the base is recessed 1.28 mm, not 0.64 mm. It is not known which dimension the "D1" equation drives.

### Measured from the exported 3MF mesh (2026-12-16)
Measured by slicing the mesh in the SOLIDWORKS export (`pencil_grip_v1.3MF`, unit millimetre, no transform), opened read-only. This is the geometry that was exported, not the equation values above. Diameters are of the circle the mesh facets sit on; the flats between facets are about 0.02 mm smaller. The mesh only gives the bore, so it cannot split it into pencil, clearance and hole_comp.
- height: 100.0 mm
- outer: round rod, 10.84 mm, with the top and bottom edges rounded (radius about 0.84 mm)
- bore: round, 7.48 mm, only from 60 mm to 100 mm. It is 40 mm deep and open at the top. The bore floor and the entry edge are rounded (about 0.84 mm), so the opening widens to about 9.1 mm at the top face. Below 60 mm the part is solid.
- wall around the bore: 1.68 mm = 4.0 line widths
- base: code "V1" (it reads correctly from underneath) is recessed 1.28 mm into the bottom face.
- G-code check (`pencil_grip_v1.gcode.3mf`, G-code only): printed with a brim. The bore toolpath gives about 7.46 mm, which matches the mesh. There are 4 lines around the bore. The solid lower 60 mm is printed as walls plus 35% sparse infill.

## Result
From the "v1 issues" section of the design_v02 notes:
- too tight - pencil wouldn't fit
- print time too long - 1.5 hrs

From the planning chat: the pencil goes in only a few cm, and only with force. A short test ring did not show this, because the friction builds up over the length of the tube.

### Bore measured with calipers (2026-12-18)
- Vernier calipers (Spurtar TVC0104M6), 0.02 mm graduations, no zero error assumed. Three readings: 7.08, 7.10 and 7.06 mm.
- Bore 7.08 mm ± 0.02 mm. The ± 0.02 mm is the calipers' resolution, which here equals half the range of the readings.
- Where in the bore the readings were taken: not recorded.
- Compared with the model's 7.48 mm bore, the printed bore is 0.40 mm smaller. It is also smaller than the 7.5 mm across-corners size of the pencil, which fits with the pencil only going in a few cm, with force.

## Next step
Carried out in design_v02: make it a plain tube with a stopper 40 mm in.

## Photos and videos (videos: local file name, or link once uploaded)
Photos: none yet (`photos/`).
Videos: not recorded.

## Original notes
No notes file existed in this folder.
