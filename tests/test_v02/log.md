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
- height: 30 layers
- print time: not recorded (no .gcode.3mf saved)
- filament: not recorded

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
