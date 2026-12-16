# Lessons

What has been learnt so far, with where it came from.

## Design for printing
- **Wall thickness must be a multiple of the line width (about 0.42 mm), not of the layer height.** With a 0.4 mm nozzle, 4 walls = 4 x 0.42 = 1.68 mm. (Planning chat, Nov 2026)
- **Printed holes come out about 0.1-0.2 mm undersize.** This is a fixed amount, not a percentage, so it is added to the bore as `hole_comp` rather than scaled. (Planning chat, Nov 2026)

## Fit
- **The pencil must go in and come back out, so aim for a light push, not a press fit.** The grip still holds with some clearance because the pencil angles slightly and grips. (test_v02 result, 5 Nov 2026; planning chat)
- **A short test ring can't show the friction that builds up over a long tube.** Prototype design_v01 only took the pencil a few cm, and only with force. (design_v01 result, planning chat)

## SOLIDWORKS
- **Check that the bore dimension really updates when equation values change.** On 5 Nov 2026 it was found not to, so some test rings may not match their logged values. (Planning chat) Suggested check, added at repo set-up: force a rebuild (Ctrl+Q) and measure the bore in the model before exporting.

## Printing
- **Stringing can stop the pencil fitting at all.** design_v02 had to be trimmed before it could be tested. Things to try: dry the filament, lower the nozzle temperature by 5-10 C, more retraction. (design_v02 result; cause still to be found, see backlog.md)
- **Long prints slow down testing.** design_v01 took 1.5 h and design_v02 1 h 10 min. (design_v01 and v02 results)

## Records
- **Videos are kept locally (git ignores them) and need backing up separately.** (Planning chat)
- **Record each test's result in its own folder straight away.** The old notes recorded each version's problems in the next version's folder, and the results for test_v04, v06 and v07 were never written down. (Repo set-up, 16 Dec 2026)
