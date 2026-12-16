# design_v02 (prototype v02)
Status: tested (retest after trimming the strings is planned)
Based on: design_v01
Dates (designed, printed, tested): designed 2026-11-05 (approx., SLDPRT modified 23:41); sliced 2026-11-05 23:57 (approx.); printed not recorded; tested not recorded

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

## Result
From the "v2 issues" section of the design_v03 notes:
- lots stringing
- still too long (1 hr 10)
- remeasured pencil diameter - 7.5mm ->7.52mm 7.54mm, 7.46mm

From the planning chat: the stringing was so bad that the pencil could not fit, so the fit itself has not been tested yet.

## Next step
1. Photograph it as printed.
2. Trim the strings and photograph it again.
3. Test the fit.
If it fits, design_v03 only needs to fix the stringing (dry the filament, lower the nozzle temperature by 5-10 C, more retraction).

## Photos and videos (videos: local file name, or link once uploaded)
Photos: none yet (`photos/`).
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
