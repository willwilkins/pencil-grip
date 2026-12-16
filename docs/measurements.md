# Measurements

## Pencil: Staedtler Noris (short, hexagonal)

| Date | What | Method | Value |
|---|---|---|---|
| 2026-11-05 (approx.) | Across corners | Ruler, by eye | 7.25 mm (estimate) |
| 2026-11-05 (approx.) | Across flats | Ruler, by eye | about 6.5 mm |
| 2026-11-06 | Across corners, three readings | not recorded | 7.46, 7.52, 7.54 mm |

**Value in use: 7.5 mm across corners.**

Still to do: measure with digital or dial calipers (0.02 mm resolution is fine). Record each reading and where on the pencil it was taken.

## Printed bores

| Version | Designed bore | Measured | Method | Notes |
|---|---|---|---|---|
| test_v05 | 7.75 mm (7.5 + 0.1 + 0.15) | about 0.8-0.9 mm too large | not recorded | Open question. The exported mesh and the saved G-code both have a 7.75 mm bore (see "Model geometry from 3MF exports" below), so the oversize is not in the files. See backlog.md. |

No other bores have been measured yet. Still to do: measure the printed bores with calipers.

## Model geometry from 3MF exports

Measured on 2026-12-16 by slicing the mesh in each version's SOLIDWORKS `.3MF` export (unit millimetre, no transform), opened read-only as a zip file. This is the geometry that was exported, which may differ from the equation values logged at the time (the bore dimension did not always update). Each bore and outer profile is round, not hexagonal. Diameters are of the circle the mesh facets sit on; the flats between facets are about 0.02 mm smaller. The mesh only gives the whole bore, so it cannot be split into pencil, clearance and hole_comp.

The G-code check uses the outer-wall toolpath along the bore in the `.gcode.3mf` (these files hold G-code only, no mesh): bore = 2 x (toolpath radius - 0.21 mm). Every sliced footprint matches the mesh, so Bambu Studio did not scale anything. X-Y hole and contour compensation are 0 in every slice.

| Version | Code in base | Height | Bore | Outer | Wall (min at facets) | Line widths (wall / 0.42) | G-code bore | Notes |
|---|---|---|---|---|---|---|---|---|
| test_v01 | "T1", recessed 0.32 mm into the top of a 0.64 mm floor | 3.20 mm (20 x 0.16) | 7.35 mm | 10.71 mm | 1.68 mm (1.673) | 4.0 | no G-code saved | Bambu Studio copy `pencil_grip_test_v1.1.3mf` has the same mesh, only moved to the plate centre. |
| test_v02 | "T2", cut through the 0.64 mm floor | 3.20 mm (20 x 0.16) | 7.35 mm | 10.71 mm | 1.68 mm (1.673) | 4.0 | no G-code saved | Same height and bore as test_v01, although the notes say 30 layers and pencil 7.5. |
| test_v03 | "T3", through | 9.60 mm (60 x 0.16) | 7.35 mm | 10.71 mm | 1.68 mm (1.672) | 4.0 | about 7.33-7.34 mm | Bore unchanged since test_v01. |
| test_v04 | "T4", through | 9.60 mm | 7.35 mm | 10.71 mm | 1.68 mm (1.672) | 4.0 | about 7.33-7.34 mm | Wall toolpaths are the same as test_v03's. The clearance change did not reach the model. |
| test_v05 | "T5", through | 9.60 mm | 7.75 mm | 11.11 mm | 1.68 mm (1.672) | 4.0 | about 7.74 mm | Matches 7.5 + 0.1 + 0.15. |
| test_v06 | "T6", through | 9.60 mm | 7.55 mm | 10.91 mm | 1.68 mm (1.672) | 4.0 | about 7.53 mm | |
| test_v07 | "T7", through | 9.60 mm | 7.50 mm | 10.86 mm | 1.68 mm (1.672) | 4.0 | about 7.49 mm | |
| design_v01 | "V1", recessed 1.28 mm into the bottom face | 100.0 mm | 7.48 mm, from 60 to 100 mm only (40 mm deep, open at the top) | 10.84 mm | 1.68 mm (1.674) | 4.0 | about 7.46 mm | Solid below 60 mm. Ends and bore edges rounded (about 0.84 mm). |
| design_v02 | none | 100.0 mm | 7.48 mm, 0 to 42.36 mm, then a cone to a point at 48.72 mm; 7.48 mm again from 50.0 to 100 mm | 10.84 mm | 1.68 mm (1.674) | 4.0 | about 7.46 mm | Solid stopper from 48.72 to 50.00 mm. Above it, a tapered slot cuts right across the tube: about 1.6 mm wide at 50 mm, widening to about 9.0 mm at 99 mm. |

Bambu Studio prints 4 lines across every 1.68 mm wall (outer wall 0.42 mm, two inner walls of about 0.47 mm, outer wall 0.42 mm). This is although its wall loops setting is 6 for the tests and design_v01, and 4 for design_v02. The layer height in every slice is 0.16 mm, with a 0.2 mm first layer.

### Saved equations compared with the mesh

Equation values read on 2026-12-16 from each saved `.SLDPRT` (opened read-only as raw bytes). Only test_v05, test_v06 and test_v07 have the equation `"D1@Sketch1" = "bore"`, which links the bore sketch dimension to the variable. In test_v01 to test_v04 the bore stayed at 7.35 mm whatever the variables said.

| Version | Bore equation | Values in the saved part | Bore variable | Mesh bore | Linked to "bore"? |
|---|---|---|---|---|---|
| test_v01 | pencil - fit + hole_comp | 7.25, fit 0.05, 0.15 | 7.35 mm | 7.35 mm | no |
| test_v02 | pencil - fit + hole_comp | 7.5, fit 0.05, 0.15 | 7.6 mm | 7.35 mm | no |
| test_v03 | pencil - fit + hole_comp | 7.5, fit -0.1, 0.15 | 7.75 mm | 7.35 mm | no |
| test_v04 | pencil + clearance + hole_comp | 7.5, 1, 0.15 | 8.65 mm | 7.35 mm | no |
| test_v05 | pencil + clearance + hole_comp | 7.5, 0.1, 0.15 | 7.75 mm | 7.75 mm | yes |
| test_v06 | pencil + clearance + hole_comp | 7.5, 0.05, 0 | 7.55 mm | 7.55 mm | yes |
| test_v07 | pencil + clearance + hole_comp | 7.5, 0, 0 | 7.5 mm | 7.50 mm | yes |
| design_v01 | pencil + clearance + hole_comp | 7.5, -0.02, 0 | 7.48 mm | 7.48 mm | no link equation found |
| design_v02 | pencil + clearance + hole_comp | 7.5, -0.02, 0 | 7.48 mm | 7.48 mm | no link equation found |

Heights all match layer_count x 0.16 mm (20 layers for test_v01 and test_v02, 60 after that). The test floors are 0.64 mm in every mesh, but base_thickness is 1.28 mm in the equations from test_v02 onwards.

## Model constants (SOLIDWORKS global variables)

| Name | Value | Notes |
|---|---|---|
| pencil | 7.5 mm | see above |
| line_width | 0.42 mm | 0.4 mm nozzle |
| walls | 4 | wall = 4 x 0.42 = 1.68 mm |
| clearance | not settled | bore = pencil + clearance + hole_comp |
| hole_comp | 0.15 mm (used in test_v05) | printed holes are about 0.1-0.2 mm undersize |

## Printer and slicer
- Printer: Bambu Lab A1 mini, 0.4 mm nozzle
- Slicer: Bambu Studio
- Filament: PLA (Bambu Studio reports "Generic PLA", colour #00AE42, in every sliced file so far)
- CAD: SOLIDWORKS for Makers
