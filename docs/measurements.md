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
| test_v05 | 7.75 mm (7.5 + 0.1 + 0.15) | about 0.8-0.9 mm too large | not recorded | Open question: the model's bore may not have updated with the equations. See backlog.md. |

No other bores have been measured yet. Still to do: measure the printed bores with calipers.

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
