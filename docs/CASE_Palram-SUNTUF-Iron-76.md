# Case: manufacturer product to Revit family — Palram SUNTUF Iron 76

A corrugated polycarbonate sheet built from the manufacturer's public data sheet, with a type catalogue, shared parameters and a support-spacing lookup taken from the catalogue.

> This is an independent sample made from public data. It is not an official Palram library and has not been reviewed by Palram. SUNTUF is a trademark of Palram Industries.

![SUNTUF Iron 76 sheet](img/NLX_Generic_WorkPlane_Palram-SUNTUF-Iron-76.png)

![End view showing the sinusoidal profile](img/NLX_Generic_WorkPlane_Palram-SUNTUF-Iron-76_end.png)

## Files

| File | What it is |
|---|---|
| `families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-Iron-76.rfa` | the family (Generic Model, work-plane based, Revit 2026) |
| `families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-Iron-76.txt` | type catalogue, 16 types |
| `standards/NLX_Shared_Parameters.txt` | shared parameter file used by the family |

## Source data

Palram "SUNTUF Polycarbonate Corrugated Sheets" data sheet (US edition), tables "Standard Available Profiles with Configuration and Support Distances" (pp. 12–13) and "Standard Available Dimensions" (p. 20). The data sheet gives inches; the sheets are manufactured to millimetre sizes, so the inch values are rounded conversions.

| Catalogue value (Iron 76) | In the data sheet | Used in the family |
|---|---|---|
| Pitch | 3 in | 76 mm |
| Depth | 5/8 in | 16 mm |
| Sheet widths | 26, 34, 35.4, 49.6 in | 660, 860, 900, 1260 mm |
| Thickness | 0.03–0.06 in | 0.8, 1.0, 1.2, 1.5 mm |
| Length | 5–38 ft | instance parameter, checked against 1524–11582 mm |
| Side lap | 1 corrugation; width 50 in, net coverage 47.8 in | 56 mm |
| Weight | 0.22 lb/ft² at 0.031 in | 1.07 kg/m² at 0.8 mm |
| Max support spacing at 0.031 in, load 10 / 16 / 23 psf | roof slope 10–20%: 33 / 27 / 24 in; slope over 20%: 39 / 31 / 26 in; wall: 47 / 43 / 37 in | 838 / 686 / 610, 991 / 787 / 660, 1194 / 1092 / 940 mm at 0.48 / 0.77 / 1.10 kPa |

## What the family does

- **Types from a catalogue.** 4 widths × 4 thicknesses load from the `.txt` type catalogue; only the types you pick enter the project.
- **Width drives the geometry.** The profile is modelled once at full width and trimmed by a void whose start follows `NLX_Sheet Width`, so every width regenerates without a new sketch.
- **Length is an instance parameter**, with a yes/no check that it is inside the catalogue range.
- **Calculated values:** number of corrugations, net coverage width, covered area, sheet weight.
- **Support spacing lookup.** Enter the design load (kPa) and the application code (1 roof slope 10–20%, 2 roof slope over 20%, 3 wall); `NLX_Max Support Spacing` returns the catalogue value. It returns 0 when the load is above the tabulated range or the thickness has no catalogue data.
- **Shared parameters** for everything that should schedule or tag: width, thickness, length, net coverage width, unit weight, sheet weight, covered area, max support spacing.
- **Identity data:** manufacturer, model, description, URL.

## Checks done

- Every catalogue width was flexed in the family: the solid measures 660, 900 and 1260 mm.
- Types `Iron 76 - 860 x 1.2` and `Iron 76 - 660 x 0.8` were loaded from the type catalogue into an empty project and their values read back correctly.

## Assumptions and limits

- The profile is drawn as tangent circular arcs through the crest and valley points, not as a true sine curve. The data sheet gives pitch and depth only.
- Sheet thickness is a data parameter. The solid has a fixed 1 mm thickness for all types.
- Unit weight is from the catalogue for 0.8 mm only. For 1.0, 1.2 and 1.5 mm it is scaled in proportion to thickness.
- Support spacing is tabulated for 0.8 mm only. For other thicknesses the lookup is switched off and returns 0.
- The 56 mm side lap is derived from the one configuration the data sheet shows (50 in width). For the other widths it is assumed to be the same one-corrugation lap.
- The 860 mm width is read from the rounded 34 in value; it should be checked against Palram's metric profiles catalogue before use on a real project.
- Fixings, end laps, minimum slope and bending radius are not modelled.
- The family was not placed on a sloped roof in a project; only loading and type values were tested.
