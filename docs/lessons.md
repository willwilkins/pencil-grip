# Lessons

What has been learnt so far, with where it came from.

## Design for printing
- **Wall thickness must be a multiple of the line width (about 0.42 mm), not of the layer height.** With a 0.4 mm nozzle, 4 walls = 4 x 0.42 = 1.68 mm. (Planning chat, Nov 2026)
- **Printed holes come out about 0.1-0.2 mm undersize.** This is a fixed amount, not a percentage, so it is added to the bore as `hole_comp` rather than scaled. (Planning chat, Nov 2026)
  - The prototypes came out further under than this: design_v01 measured 7.08 mm and design_v02 7.24 mm (mean), against a 7.48 mm model bore. That is 0.40 mm and 0.24 mm undersize. (Calipers, 18 Dec 2026)

## Fit
- **The pencil's corners are rounded, so across corners is much less than a sharp hexagon would give.** Pencil 1 measured 6.90 mm across flats and 7.45 mm across corners; sharp corners would give about 7.97 mm. A round bore only touches these rounded corners. (Pencil measurements, 18 Dec 2026)
- **The pencil must go in and come back out, so aim for a light push, not a press fit.** The grip still holds with some clearance because the pencil angles slightly and grips. (test_v02 result, 5 Nov 2026; planning chat)
- **Tests v01 to v04 were all the same ring as far as the bore goes (7.35 mm), so "still too tight" each time tells you about 7.35 mm only.** The first real bore changes were test_v05 (7.75), test_v06 (7.55) and test_v07 (7.50). (3MF meshes, 16 Dec 2026)
- **A tube split into two prongs splays open if the bore is smaller than the pencil.** design_v02's slotted top opened up when the pencil was pushed in; its bore measured about 7.24 mm against the pencil's 7.5 mm. (design_v02 retest, 18 Dec 2026)
- **A short test ring can't show the friction that builds up over a long tube.** Prototype design_v01 only took the pencil a few cm, and only with force. (design_v01 result, planning chat)
- **Correct the hole size in one place only.** Either add `hole_comp` to the bore in SOLIDWORKS, or set X-Y hole compensation in Bambu Studio, not both, or the hole is corrected twice. (18 Dec 2026)

## SOLIDWORKS
- **A global variable only changes the model if a dimension is linked to it.** test_v01 to test_v04 calculated a `bore` variable, but the bore's sketch dimension held a fixed number, not a link (see the next lesson for how). So every change to pencil, fit or clearance did nothing, and all four rings exported with the same 7.35 mm bore. The link `"D1@Sketch1" = "bore"` first appears in test_v05. This explains the 5 Nov "bore not updating" problem; it wasn't a SOLIDWORKS bug or a missed save. (SLDPRT equations and 3MF meshes, checked 16 Dec 2026)
- **Start a link to a variable with `=`.** In test_v01 the bore dimension was entered as `bore` with no `=`, so SOLIDWORKS stored the variable's value at that moment (7.35 mm) as a plain number, not a link. Type `=` and pick the variable from the list. It should enter `="bore"`, and the dimension should then show Σ. (test_v01, 18 Dec 2026)
- **After changing a variable, check the dimension it should drive before exporting.** The dimension should show the Σ (equation) symbol and the new value. The same problem may affect the test floors: base_thickness says 1.28 mm, but every exported floor is 0.64 mm. (16 Dec 2026)
- **Exporting doesn't need a save.** A 3MF export takes the model as it is open in SOLIDWORKS; saving only changes what the .SLDPRT on disk says. (16 Dec 2026)

## Printing
- **Stringing can stop the pencil fitting at all.** design_v02 had to be trimmed before it could be tested. Once trimmed (18 Dec 2026), a pencil fitted; a little stringing was left. Things to try: dry the filament, lower the nozzle temperature by 5-10 C, more retraction. (design_v02 result; cause still to be found, see backlog.md)
- **Long prints slow down testing.** design_v01 took 1.5 h and design_v02 1 h 10 min. (design_v01 and v02 results)

- **Printing cooler reduces stringing.** On the temperature tower, stringing was significant at 210-230 C, noticeable at 200-205 C and very minor at 190 C. The prototypes were printed at 220 C, which probably explains much of their stringing. (Temperature tower, 18 Dec 2026)
- **Printing too cool has its own risks:** weaker bonding between layers, less even flow (gaps or thin lines), rough walls, corners lifting off the plate, and a duller or cloudier finish. (General advice, not yet seen in our prints, 18 Dec 2026)
- **The Elegoo translucent PLA seems to print best nearer 190 C than 230 C.** 190 C is best for stringing, but isn't confirmed as best overall until the layers have been checked on a real print. (Temperature tower, 18 Dec 2026)
- **Temperature towers from MakerWorld need their temperature changes added by hand.** MakerWorld doesn't allow custom G-code in uploads, and the labels are only part of the shape. In Bambu Studio: slice, open Preview, drag the layer slider to the layer, right-click the **+**, choose Add Custom G-code and enter, for example, `M104 S225`. Slice again and check the temperature view before printing. (Temperature tower, 18 Dec 2026)
- **Changing the filament profile on a downloaded project can go with losing the designer's other settings.** Compare the process settings as well before slicing. (All-in-one test, 18 Dec 2026)

## Records
- **Videos are kept locally (git ignores them) and need backing up separately.** (Planning chat)
- **Record each test's result in its own folder straight away.** The old notes recorded each version's problems in the next version's folder, and the results for test_v04, v06 and v07 were never written down. (Repo set-up, 16 Dec 2026)
