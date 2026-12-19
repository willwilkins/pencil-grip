# Design decisions

Newest at the bottom. Dates marked "approx." come from file modification dates.

## 2026-11-05 (approx.): Test rings with strong walls, no infill, no brim; 4 walls
**Decision:** use strong-wall print settings with no infill and no brim, and make the ring 4 walls thick.
**Reason:** not recorded beyond the original test_v01 notes.

## 2026-11-05 (approx.): Pencil diameter 7.25 mm -> 7.5 mm
**Decision:** model the pencil at 7.5 mm across corners (test_v02 onwards).
**Reason:** test_v01, modelled at 7.25 mm (a by-eye estimate), was too tight and stripped paint off the pencil. Re-measuring on 6 Nov gave 7.46, 7.52 and 7.54 mm, which supports 7.5 mm.

## 2026-11-05 (approx.): Test rings 20 -> 30 layers tall
**Decision:** make the test ring taller (test_v02, and taller again in test_v03).
**Reason:** test_v01 was too short, and the test code inside the base could not be seen.

## 2026-11-05 (approx.): Aim for a light push, not a press fit
**Decision:** give the pencil clearance instead of an interference fit (fit -0.05 -> tolerance +0.1 in test_v03).
**Reason:** the pencil has to go in and come back out. It still grips with some clearance because it angles slightly in the bore.

## 2026-11-05 (approx.): Bore equation pencil + clearance + hole_comp
**Decision:** change the bore equation from `pencil - fit + hole_comp` to `pencil + clearance + hole_comp` (test_v04).
**Reason:** test_v03 was still a press fit. A positive clearance is clearer to reason about than a negative fit.

## Date not recorded: Wall thickness from line width; global variables
**Decision:** drive the model from SOLIDWORKS global variables, with `line_width` 0.42 and `walls` 4 (wall 1.68 mm). Build it as an outer extrude, then a bore cut.
**Reason:** wall thickness must be a multiple of the line width so the slicer prints whole lines. Global variables let one value change all the dimensions.

## 2026-11-05 (approx.): Prototype design_v02 as a plain tube with a stopper 40 mm in
**Decision:** make the grip a plain tube with a stopper 40 mm in.
**Reason:** design_v01 was too tight and took 1.5 h to print. The notes say a stopper is stronger than infill.
**Alternatives noted:** go back to a clearance of 0 with a small internal bump at the end, or keep the tolerance and cut a U-shaped slot so the tube can stretch (both in backlog.md).

## 2026-11-06 (approx.): Prototype design_v03 with thinner walls
**Decision:** thin the walls in design_v03.
**Reason:** design_v02 still took 1 h 10 min to print. Not modelled yet.

## 2026-12-16: Publish CAD and print files with their embedded metadata
**Decision:** leave the files unchanged in the public repo. This includes the Bambu account ID (DesignerUserId) in the Bambu Studio files, and the saved folder paths and Windows user name ("willi") inside the .SLDPRT files.
**Reason:** the information is low-risk (no email, password or location). Stripping it would break the rule never to edit committed CAD and print files. The repo is already public, so removing it would also mean recreating the repo.

## 2026-12-18: Don't take design_v02's two-prong top forward; keep a plain cylindrical bore
**Decision:** don't develop design_v02's slotted, two-prong design further. Go with a plain cylindrical bore.
**Reason:** after trimming the strings, a pencil fits in design_v02, but pushing it in splays the two prongs apart. The user judges that a bad design, probably caused by the bore being too small (it measured 7.12 to 7.36 mm against the pencil's 7.5 mm). The user prefers the simplicity and speed of a plain cylindrical design, which has already been shown to work.
**Alternative noted:** a bore that is larger at the base and slightly smaller towards the top, so the prongs hold the pencil (in backlog.md).

## 2026-12-18: Keep printer calibration in this project, in print_calibration/
**Decision:** store the calibration test prints and their log in `print_calibration/`. Downloaded models stay local and out of git.
**Reason:** the user wasn't sure they belong here, but feels they are relevant to print quality. The results decide the grip's bore and temperature. The repo is public and the models are other people's work, two of them under a Standard Digital File License.

## 2026-12-18: Keep the current flow ratio (tile 0) for the Elegoo PLA for now
**Decision:** choose tile 0 in flow rate calibration 1, which keeps the profile's own flow ratio. This replaces the midpoint of about 0.956 considered first.
**Reason:** tiles 0 and -5 were very hard to tell apart and neither had gaps, but the user judged 0 marginally smoother. It is provisional: calibration 2 failed because of a filament jam. Details are in print_calibration/log.md.
