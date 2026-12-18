# design_v02 (prototype v02)
Status: tested (retested after trimming on 2026-12-18; not taken forward)
Based on: design_v01
Dates (designed, printed, tested): designed 2026-11-05 (approx., SLDPRT modified 23:41); sliced 2026-11-05 23:57 (approx.); printed not recorded; tested not recorded (first try, before trimming); photographed with its stringing 2026-12-17; strings trimmed, photographed and retested 2026-12-18

## Goal and changes
Fix the tightness and long print time of design_v01.
- Made a plain tube with a stopper 40 mm in, which is stronger than infill.
- The notes list two other ideas for the tightness (now in backlog.md): go back to a clearance of 0 with a small internal bump at the end to hold the pencil, or keep the same tolerance and cut a U-shaped slot down the middle so the tube can stretch.

## Settings (pencil, clearance, hole_comp, walls, height, print time, filament)
- pencil: not recorded
- clearance: not recorded
- hole_comp: not recorded
- walls: not recorded
- height: not recorded (stopper 40 mm in)
- print time: 71.3 min (Bambu Studio estimate, 4275 s; the notes say 1 h 10 min)
- filament: 4.94 g (Bambu Studio estimate)

### From the SOLIDWORKS equations (read from the saved .SLDPRT, 2026-12-16)
Read from the equations stored in `pencil_grip_v2.SLDPRT` (opened read-only as raw bytes, not in SOLIDWORKS). These are the values in the saved part, which are not necessarily what was exported: compare with the measured block below.
- equation: bore = pencil_diameter + clearance + hole_comp
- pencil_diameter 7.5 mm, clearance -0.02 mm, hole_comp 0 mm, so the bore variable is 7.48 mm
- layer_height 0.16 mm, wall_line_count 4, grip length 100 mm (drives Boss-Extrude1), bore_depth 50 mm
- text_layer_depth 4, and an equation "D1" = layer_height x text_layer_depth (0.64 mm). There is no code in this part's base.
- Cut-Extrude4 = base_thickness; Fillet1, Chamfer1 and Fillet3 = wall_thickness / 2
- I found no equation that links a sketch dimension to "bore" in this part.
- Compared with the mesh: bore 7.48 mm and length 100 mm match. bore_depth 50 mm matches the upper (slotted) bore, which runs from the top face down to 50.0 mm. The lower bore runs 42.36 mm from the bottom face as a cylinder, then a cone to 48.72 mm. The solid stopper between them is 1.28 mm thick. "Stopper 40 mm in" in the notes does not match any of these exactly.

### Measured from the exported 3MF mesh (2026-12-16)
Measured by slicing the mesh in the SOLIDWORKS export (`pencil_grip_v2.3MF`, unit millimetre, no transform), opened read-only. This is the geometry that was exported, not the equation values above. Diameters are of the circle the mesh facets sit on; the flats between facets are about 0.02 mm smaller. The mesh only gives the bore, so it cannot split it into pencil, clearance and hole_comp.
- height: 100.0 mm
- outer: round, 10.84 mm, with rounded end edges (radius about 0.84 mm)
- wall: 1.68 mm = 4.0 line widths
- below the stopper (0 to 42.36 mm): round bore, 7.48 mm, open at the bottom face, with a rounded entry edge.
- stopper: the bore ends in a cone from 42.36 mm to a point at 48.72 mm, then the part is solid up to 50.00 mm (1.28 mm of solid above the cone tip).
- above the stopper (50.0 to 100 mm): the same 7.48 mm round bore, but a tapered slot is cut right across the tube. It splits this half into two jaws. The slot is about 1.6 mm wide at 50 mm (rounded root) and widens steadily to about 9.0 mm at 99 mm (about 0.15 mm wider per mm of height). The notes do not mention this slot. They do list "cut extrude a u shape down the middle" as an option.
- base: no test code.
- G-code check (`pencil_grip_v2.gcode.3mf`, G-code only): printed with a brim. The bore toolpath gives about 7.46 mm, which matches the mesh. The slot is in the toolpaths: there are two separate wall loops at 70 mm. There are 4 lines across the wall.

## Result
From the "v2 issues" section of the design_v03 notes:
- lots stringing
- still too long (1 hr 10)
- remeasured pencil diameter - 7.5mm ->7.52mm 7.54mm, 7.46mm

From the planning chat: the stringing was so bad that the pencil could not fit, so the fit itself had not been tested. (Superseded by the retest below.)

### Retest after trimming the strings (2026-12-18)
- Photographed as printed, with its stringing, on 2026-12-17.
- Strings trimmed on 2026-12-18. A little stringing is left, but it is a lot better.
- A pencil now fits inside. Photographed with the pencil in it.
- **Pushing the pencil in splays the two prongs apart.** The user judges this a bad design and does not want to take it forward.
- The user thinks this is because the bore is too small.
- Bore measured with vernier calipers (Spurtar TVC0104M6, 0.02 mm graduations), three readings: 7.12, 7.24 and 7.36 mm. Mean 7.24 mm, ± 0.12 mm (half the range; the spread is much larger than the calipers' 0.02 mm). Where in the bore and in which direction the readings were taken: not recorded.
- There is a lot of stringing visible inside the bore. The user attributes the spread of the readings to it, so the readings are affected by the stringing.
- Compared with the model's 7.48 mm bore, the mean reading is 0.24 mm smaller. All three readings are smaller than the 7.5 mm across-corners size of the pencil, which fits with the user's view that the bore is too small.

## Next step
Photographing, trimming and retesting were done on 2026-12-17 and 2026-12-18 (see Result).

Not taken forward (2026-12-18, see decisions.md). A possible fix for the splaying prongs, noted in backlog.md: make the bore larger at the base and slightly smaller towards the top, so the prongs hold the pencil. The user prefers the simplicity and speed of a plain cylindrical design instead, as that has already been shown to work.

## Photos and videos (videos: local file name, or link once uploaded)
Photos: taken 2026-12-17 (as printed, with stringing) and 2026-12-18 (after trimming, with a pencil inside). A photo of the stringing inside the bore is planned. None added to `photos/` yet; file names not recorded.
Videos: not recorded.

## Original notes

From `designs/v2/change_log.md.txt` (file modified 2026-11-06 01:17), copied unedited:

```text
v1 issues
- too tight - pencil wouldn't fit
- print time too long - 1.5 hrs

v2 changes
- make just tubular, and a stopper 40 mm in - stronger than infill

to fix tightness, either:
- revert to clearance/tolerance = 0
with a small internal bump to press it at the end for hold?

or
- keep same tolerance, cut extrude a u shape down the middle which can stretch
- also 
```
