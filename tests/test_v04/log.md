# test_v04
Status: designed (sliced; whether it was printed is not recorded)
Based on: test_v03
Dates (designed, printed, tested): designed 2026-11-05 (approx., SLDPRT modified 16:30); sliced 2026-11-05 16:33 (approx.); printed not recorded; tested not recorded

## Goal and changes
Fix the press fit in test_v03 by changing from a fit to a clearance.
- Bore equation changed to bore = pencil_diameter + clearance + hole_comp.
- The notes say "previously was 0.1 -> 1mm". It is not clear whether the clearance was set to 1 mm or 0.1 mm. This is an open question: see the test_v05 result and backlog.md.

## Settings (pencil, clearance, hole_comp, walls, height, print time, filament)
- pencil: not recorded
- clearance: not recorded (see "0.1 -> 1mm" above)
- hole_comp: not recorded
- walls: not recorded
- height: not recorded
- print time: 13.7 min (Bambu Studio estimate, 822 s)
- filament: 0.65 g (Bambu Studio estimate)

## Result
Not recorded. There are no notes in the test_v05 folder.

## Next step
Not recorded. Check the clearance value in the v04 equations in SOLIDWORKS (see the v05 oversize question in backlog.md).

## Photos and videos (videos: local file name, or link once uploaded)
Photos: none yet (`photos/`).
Videos: not recorded.

## Original notes

From `tests/test_v4/change_log.txt.txt` (file modified 2026-11-05 16:32), copied unedited:

```text
v2 issues
- too tight still (press fit)

changes
- change fit to clearance (previously was 0.1 -> 1mm, bore = pencil_diameter + clearance + hole_comp)
```
