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
