# Case: manufacturer catalogue to Revit families and a showcase template — Palram SUNTUF

Seven families of corrugated polycarbonate sheet built from the manufacturer's public catalogues, with type catalogues, shared parameters and a showcase template that counts the sheets laid on seven roofs.

> This is an independent study project made from public data. It is not an official Palram library and has not been reviewed by Palram. SUNTUF is a trademark of Palram Industries Ltd. Articles such as `STF-IR76-0.8-1260-3000` are my own designations, not manufacturer part numbers.

![Showcase template: fifty sheet samples and seven sloped roofs](img/palram/Showcase.png)

## Files

| File | What it is |
|---|---|
| `families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-*.rfa` | seven sheet families (Generic Model, work-plane based, Revit 2026) |
| `families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-*.txt` | type catalogues, 50 types in all |
| `families/Manufacturer/NLX_Profile_Sheet-Section.rfa` | nested sweep profile used by all seven families |
| `templates/NLX_Palram-SUNTUF_Template_r2026_v1.2.rte` | showcase template: all 50 types loaded, two zones, four schedules, four sheets |
| `standards/NLX_Shared_Parameters.txt` | shared parameter file for the `NLX_` parameters |

To load a family: Insert → Load Family, pick the `.rfa`; Revit opens the `.txt` catalogue of the same name and lets you choose types. Sheet length is the instance parameter `NLX_Sheet Length`.

## The seven profiles

| Profile | Shape | Pitch / depth, mm | Sheet widths, mm | Net coverage, mm | Thickness, mm | Length, mm | Types |
|---|---|---|---|---|---|---|---|
| Iron 76 | sinusoidal | 76 / 16 | 660, 860, 900, 1260 | 608, 760, 836, 1216 | 0.8, 1.0, 1.2, 1.5 | 1524–11582 | 16 |
| Greca 76 | trapezoidal | 76 / 18 | 810, 1040, 1260, 1870 | 760, 988, 1216, 1824 | 0.8, 1.0, 1.2, 1.5 | 1524–11582 | 16 |
| Omega 76 | rib and flat | 76 / 15 | 1260, 1870 | 1216, 1824 | 0.8 | 1500–11600 | 2 |
| Mini 32 | sinusoidal | 32 / 9 | 480, 1040 | 448, 992 | 0.8 | 1500–6000 | 2 |
| American 4.2" | sinusoidal | 107 / 27 | 1070 | 963 | 1.0, 1.2, 1.5 | 1500–11600 | 3 |
| 5.6 Waves | sinusoidal | 177 / 51 | 920, 1100 | 885, 1062 | 1.0, 1.2, 1.5, 2.0 | 1500–6000 | 8 |
| Industrial 100 | trapezoidal with stiffening ribs | 250 / 40 | 1063 | 1000 | 1.0, 1.2, 1.5 | 1500–11600 | 3 |

The net coverage width is the laying step across the waves. It is always a whole number of pitches, so neighbouring sheets nest wave into wave.

![Profile drawings: Iron, Greca, Omega, Mini](img/palram/Booklet-Drawings-1.png)

![Profile drawings: American, Waves, Industrial](img/palram/Booklet-Drawings-2.png)

![Type catalogue: 50 types](img/palram/Booklet-Type-catalogue.png)

## How a family is built

- **Wave path.** One open sketch in the cross-section plane: tangent arcs for the sinusoidal profiles, line segments for the trapezoidal ones.
- **Swept profile.** The nested family `NLX_Profile_Sheet-Section`, a rectangle of thickness × length, is swept along the path, so the solid has the real sheet thickness.
- **Width cut.** A void extrusion trims the swept body to `NLX_Sheet Width`, so one path serves every width of the profile.
- **Calculated values:** number of corrugations, covered area, sheet weight, and a yes/no check that the length is inside the catalogue range.
- **Shared parameters** for everything that should schedule or tag: width, thickness, length, net coverage width, unit weight, sheet weight, covered area, article, maximum support spacing.

![Inside a family](img/palram/Booklet-Inside-a-family.png)

## The showcase template

- **Zone "SUNTUF sheet types":** one 1500 mm sample of each of the 50 types, seven rows by profile, each labelled "width × thickness".
- **Zone "Sheet layout on roofs of different slope":** seven roofs 5000 mm long on a frame of posts, rafters and purlins. Each roof carries its own profile in two rows with a 200 mm end lap. The roof width is an exact whole number of sheets, so no sheet overhangs the edge and none needs cutting.
- **Schedules:** `NLX_Sheet Usage by Article`, `NLX_Sheet Specification`, `NLX_Type Catalogue with Thumbnails`, `NLX_Usage by Profile`. They count the 46 sheets on the roofs: 140.5 m², 187.2 kg.
- **Sheets:** `NLX-00` start page, `NLX-01` specification, `NLX-01.1` usage by article, `NLX-02` type catalogue and usage by profile.
- **Presentation:** one colour per profile; the shade shows thickness, darker for thicker.

| Profile | Slope | Type on the roof | Roof width, mm | Sheets |
|---|---|---|---|---|
| Iron 76 | 10 % (5.7°) | 1260 × 0.8 | 3692 | 6 |
| Greca 76 | 15 % (8.5°) | 1870 × 0.8 | 3694 | 4 |
| Omega 76 | 20 % (11.3°) | 1870 × 0.8 | 3694 | 4 |
| Mini 32 | 25 % (14.0°) | 1040 × 0.8 | 4016 | 8 |
| American 4.2" | 30 % (16.7°) | 1070 × 1.0 | 3959 | 8 |
| 5.6 Waves | 40 % (21.8°) | 1100 × 1.0 | 4286 | 8 |
| Industrial 100 | 50 % (26.6°) | 1063 × 1.0 | 4063 | 8 |

10 % is the minimum slope in the Palram installation guide.

![Seven roofs, slopes from 10 to 50 %](img/palram/Booklet-Layout-examples.png)

## Source data

Public Palram SUNTUF catalogues and the installation guide. For Iron 76 the US data sheet "SUNTUF Polycarbonate Corrugated Sheets" was used as well (tables "Standard Available Profiles with Configuration and Support Distances", pp. 12–13, and "Standard Available Dimensions", p. 20); it gives inches, and the sheets are manufactured to millimetre sizes, so its inch values are rounded conversions.

## Checks done

- Every type loads from its catalogue into a project.
- The solid volume matches the calculation from the developed wave length within 1.7 %.
- The template was built by a script from a clean copy of the Revit 2026 metric default template; its views and sheets were checked on exported images.

## Assumptions and limits

- Sinusoidal profiles are drawn as tangent circular arcs through the crest and valley points, not as a true sine curve; corner fillets of the trapezoidal profiles are not modelled.
- Unit weight is calculated from the developed length of one wave at 1.2 g/cm³. The US data sheet figures differ by up to 0.04 kg/m².
- The net coverage width of Mini 32 × 480 (448 mm) is calculated, not confirmed by a document. Flange sizes of Industrial 100 and the Omega rib are scaled from catalogue drawings.
- `NLX_Max Support Spacing` is a plain instance parameter, filled from outside the family. In the template it is 0, meaning "no data", not "no supports needed".
- The 860 mm width of Iron 76 is read from the rounded 34 in value; check it against Palram's metric catalogue before use on a real project.
- Fixings, minimum bending radius and accessories are not modelled.
- In the template the graphics transparency of the material `NLX_Polycarbonate SUNTUF Clear` is lowered from 70 to 10 % so the colours read; in the families it is unchanged.
