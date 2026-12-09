# Revit Families — parametric content library

**David Keidan** · Revit family developer · Israel

משפחות Revit פרמטריות: ריהוט, ציוד מעבדה, אלמנטים אדריכליים ותגיות.

74 loadable Revit families I built: a clinic fit-out, a brewery laboratory and offices, a factory gatehouse facade, a residential interiors library, and a manufacturer set made from public catalogues, Palram SUNTUF corrugated sheets, with a showcase template. Everything here is my own work — no manufacturer downloads.

| Families | Types | Custom parameters | Parameters driven by formulas |
|---|---|---|---|
| 74 | 230 in the files, plus 50 in type catalogues | 1102 | 228 |

## Highlights

### Cabinet Parametric

<img src="docs/img/NLX_Furniture_Floor_Cabinet-Parametric.png" width="420" alt="Cabinet Parametric">

`Furniture/NLX_Furniture_Floor_Cabinet-Parametric.rfa` · Furniture · Level-based

- 78 types, 93 custom parameters, 75 of them driven by formulas
- [Parameter table](docs/PARAMETERS.md#nlx_furniture_floor_cabinet-parametric)

### Shelving Unit Parametric

<img src="docs/img/NLX_Furniture_Floor_Shelving-Unit-Parametric.png" width="420" alt="Shelving Unit Parametric">

`Furniture/NLX_Furniture_Floor_Shelving-Unit-Parametric.rfa` · Furniture · Level-based

- 20 types, 40 custom parameters, 26 of them driven by formulas
- [Parameter table](docs/PARAMETERS.md#nlx_furniture_floor_shelving-unit-parametric)

### Reception Desk L Shaped

<img src="docs/img/NLX_Furniture_Floor_Reception-Desk-L-Shaped.png" width="420" alt="Reception Desk L Shaped">

`Furniture/NLX_Furniture_Floor_Reception-Desk-L-Shaped.rfa` · Furniture · Level-based

- 2 types, 42 custom parameters, 14 of them driven by formulas, 3 nested families
- [Parameter table](docs/PARAMETERS.md#nlx_furniture_floor_reception-desk-l-shaped)

### Mirror A40 With Tube Rails

<img src="docs/img/NLX_Equipment_Wall_Mirror-A40-With-Tube-Rails.png" width="420" alt="Mirror A40 With Tube Rails">

`Plumbing/NLX_Equipment_Wall_Mirror-A40-With-Tube-Rails.rfa` · Mechanical Equipment · Hosted (wall / ceiling)

- 2 types, 33 custom parameters, 21 of them driven by formulas
- [Parameter table](docs/PARAMETERS.md#nlx_equipment_wall_mirror-a40-with-tube-rails)

### Bed Parametric

<img src="docs/img/NLX_Furniture_Floor_Bed-Parametric.png" width="420" alt="Bed Parametric">

`Furniture/NLX_Furniture_Floor_Bed-Parametric.rfa` · Furniture · Level-based

- 4 types, 77 custom parameters, 9 of them driven by formulas, 2 nested families
- [Parameter table](docs/PARAMETERS.md#nlx_furniture_floor_bed-parametric)

### Desk With Pedestal

<img src="docs/img/NLX_Furniture_Floor_Desk-With-Pedestal.png" width="420" alt="Desk With Pedestal">

`Furniture/NLX_Furniture_Floor_Desk-With-Pedestal.rfa` · Furniture · Level-based

- 9 types, 34 custom parameters, 3 of them driven by formulas, 2 nested families
- [Parameter table](docs/PARAMETERS.md#nlx_furniture_floor_desk-with-pedestal)

## Manufacturer content: Palram SUNTUF corrugated sheets

Seven families of corrugated polycarbonate sheet built from the manufacturer’s public catalogues, 50 catalogue types in all, and a showcase template that holds every type as a sample, seven roofs sloped from 10 to 50 % with the sheets laid on them, and four live schedules. Sources, checks and assumptions are in the [case notes](docs/CASE_Palram-SUNTUF.md).

[![Showcase template: fifty sheet samples and seven sloped roofs, one colour per profile](docs/img/palram/Showcase.png)](docs/CASE_Palram-SUNTUF.md)

| Family | Shape | Pitch / depth, mm | Sheet widths, mm | Thickness, mm | Catalogue types |
|---|---|---|---|---|---|
| [Iron 76](families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-Iron-76.rfa) | sinusoidal | 76 / 16 | 660, 860, 900, 1260 | 0.8, 1.0, 1.2, 1.5 | 16 |
| [Greca 76](families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-Greca-76.rfa) | trapezoidal | 76 / 18 | 810, 1040, 1260, 1870 | 0.8, 1.0, 1.2, 1.5 | 16 |
| [Omega 76](families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-Omega-76.rfa) | rib and flat | 76 / 15 | 1260, 1870 | 0.8 | 2 |
| [Mini 32](families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-Mini-32.rfa) | sinusoidal | 32 / 9 | 480, 1040 | 0.8 | 2 |
| [American 4.2" (107)](families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-American-107.rfa) | sinusoidal | 107 / 27 | 1070 | 1.0, 1.2, 1.5 | 3 |
| [5.6 Waves (177)](families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-Waves-177.rfa) | sinusoidal | 177 / 51 | 920, 1100 | 1.0, 1.2, 1.5, 2.0 | 8 |
| [Industrial 100 (250)](families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-Industrial-250.rfa) | trapezoidal with stiffening ribs | 250 / 40 | 1063 | 1.0, 1.2, 1.5 | 3 |

- **Template:** [`templates/NLX_Palram-SUNTUF_Template_r2026_v1.2.rte`](templates/NLX_Palram-SUNTUF_Template_r2026_v1.2.rte) (Revit 2026, metric, all text in English). It opens on a start page; the schedules count the 46 sheets on the roofs: 140.5 m², 187.2 kg.
- **Type catalogues:** every family has a `.txt` catalogue of the same name, so only the types you pick enter the project.
- **One architecture for all seven:** a wave path, a nested profile swept along it, and a void that trims the body to the sheet width. Each family has 15 custom parameters, 9 of them shared.

Independent study project from public data, not an official Palram library. SUNTUF is a trademark of Palram Industries Ltd.

## Israeli content: Mamad (ממ״ד) door

<img src="docs/img/NLX_Mmd_door_3d.png" alt="Mamad door family, 3D view" width="300" align="right">

[NLX_Mmd_door.rfa](families/Mmd/NLX_Mmd_door.rfa) is a wall-hosted steel swing door for the apartment protected space (Mamad), with a [type catalogue](families/Mmd/NLX_Mmd_door.txt). It is newer than the 74 families counted above.

- The leaf closes onto the frame and overlaps the opening: `Leaf Width = Width + 2 * Leaf Overlap` (868 mm for an 800 mm clear opening).
- The frame follows the host wall thickness; the threshold step (20 mm by default) is one parameter that drives the threshold, the leaf height and the rough height.
- Two checks inside the family: `Check Wall OK` (host wall not thinner than 200 mm, read through a reporting parameter) and `Check Width OK` (clear width 700 to 900 mm).
- Optional vent flange above the frame (`Vent Flange`), plan swing symbol that follows the leaf width, handles on both sides.
- 20 custom parameters, 6 formulas, 2 types in the file (70x200, 80x200) and 3 in the catalogue.

Tested with the 80x200 type in walls of 150, 200, 300 and 400 mm: the wall check says No only at 150.

![Mamad door in four wall thicknesses, plan](docs/img/NLX_Mmd_door_plan_walls.png)

Limits: dimensions come from public manufacturer drawings and several are assumptions (frame head, top overlap, flange position), marked by `Data Verified = No`. The check parameters are not shared yet, so they cannot be scheduled. The flange does not cut the wall and the handle is a placeholder block. The 200 mm and 700 to 900 mm limits are working numbers, not yet checked against the regulation text; the 20 mm step is an assumption. This is a preliminary geometry aid, not a compliance tool; it is an independent project, not manufacturer content.

## Gallery

### Manufacturer content, built from public catalogues (7)

<table>
<tr>
<td width="25%" valign="top"><a href="families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-Iron-76.rfa"><img src="docs/img/NLX_Generic_WorkPlane_Palram-SUNTUF-Iron-76_section.png" alt="Palram SUNTUF Iron 76, cross-section"></a><br><b>Palram SUNTUF Iron 76</b><br><sub>16 catalogue types · 15 params · 4 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-Greca-76.rfa"><img src="docs/img/NLX_Generic_WorkPlane_Palram-SUNTUF-Greca-76_section.png" alt="Palram SUNTUF Greca 76, cross-section"></a><br><b>Palram SUNTUF Greca 76</b><br><sub>16 catalogue types · 15 params · 4 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-Omega-76.rfa"><img src="docs/img/NLX_Generic_WorkPlane_Palram-SUNTUF-Omega-76_section.png" alt="Palram SUNTUF Omega 76, cross-section"></a><br><b>Palram SUNTUF Omega 76</b><br><sub>2 catalogue types · 15 params · 4 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-Mini-32.rfa"><img src="docs/img/NLX_Generic_WorkPlane_Palram-SUNTUF-Mini-32_section.png" alt="Palram SUNTUF Mini 32, cross-section"></a><br><b>Palram SUNTUF Mini 32</b><br><sub>2 catalogue types · 15 params · 4 formulas</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><a href="families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-American-107.rfa"><img src="docs/img/NLX_Generic_WorkPlane_Palram-SUNTUF-American-107_section.png" alt="Palram SUNTUF American 4.2 (107), cross-section"></a><br><b>Palram SUNTUF American 4.2&quot; (107)</b><br><sub>3 catalogue types · 15 params · 4 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-Waves-177.rfa"><img src="docs/img/NLX_Generic_WorkPlane_Palram-SUNTUF-Waves-177_section.png" alt="Palram SUNTUF 5.6 Waves (177), cross-section"></a><br><b>Palram SUNTUF 5.6 Waves (177)</b><br><sub>8 catalogue types · 15 params · 4 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Manufacturer/NLX_Generic_WorkPlane_Palram-SUNTUF-Industrial-250.rfa"><img src="docs/img/NLX_Generic_WorkPlane_Palram-SUNTUF-Industrial-250_section.png" alt="Palram SUNTUF Industrial 100 (250), cross-section"></a><br><b>Palram SUNTUF Industrial 100 (250)</b><br><sub>3 catalogue types · 15 params · 4 formulas</sub></td>
</tr>
</table>

### Furniture (28)

<table>
<tr>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Archive-Cabinet.rfa"><img src="docs/img/NLX_Furniture_Floor_Archive-Cabinet.png" alt="Archive Cabinet"></a><br><b>Archive Cabinet</b><br><sub>2 types · 8 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Bed-Parametric.rfa"><img src="docs/img/NLX_Furniture_Floor_Bed-Parametric.png" alt="Bed Parametric"></a><br><b>Bed Parametric</b><br><sub>4 types · 77 params · 9 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Bench-SK-1500.rfa"><img src="docs/img/NLX_Furniture_Floor_Bench-SK-1500.png" alt="Bench SK 1500"></a><br><b>Bench SK 1500</b><br><sub>1 types · 13 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Cabinet-Parametric.rfa"><img src="docs/img/NLX_Furniture_Floor_Cabinet-Parametric.png" alt="Cabinet Parametric"></a><br><b>Cabinet Parametric</b><br><sub>78 types · 93 params · 75 formulas</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Desk-With-Pedestal.rfa"><img src="docs/img/NLX_Furniture_Floor_Desk-With-Pedestal.png" alt="Desk With Pedestal"></a><br><b>Desk With Pedestal</b><br><sub>9 types · 34 params · 3 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Dining-Table.rfa"><img src="docs/img/NLX_Furniture_Floor_Dining-Table.png" alt="Dining Table"></a><br><b>Dining Table</b><br><sub>6 types · 7 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Folding-Table.rfa"><img src="docs/img/NLX_Furniture_Floor_Folding-Table.png" alt="Folding Table"></a><br><b>Folding Table</b><br><sub>6 types · 21 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Hotel-Desk-With-Minibar.rfa"><img src="docs/img/NLX_Furniture_Floor_Hotel-Desk-With-Minibar.png" alt="Hotel Desk With Minibar"></a><br><b>Hotel Desk With Minibar</b><br><sub>0 types · 14 params · 0 formulas</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Hotel-Minibar-Cabinet.rfa"><img src="docs/img/NLX_Furniture_Floor_Hotel-Minibar-Cabinet.png" alt="Hotel Minibar Cabinet"></a><br><b>Hotel Minibar Cabinet</b><br><sub>1 types · 14 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Lectern.rfa"><img src="docs/img/NLX_Furniture_Floor_Lectern.png" alt="Lectern"></a><br><b>Lectern</b><br><sub>2 types · 7 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Locker-2-Section.rfa"><img src="docs/img/NLX_Furniture_Floor_Locker-2-Section.png" alt="Locker 2 Section"></a><br><b>Locker 2 Section</b><br><sub>2 types · 8 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Mobile-Flipchart.rfa"><img src="docs/img/NLX_Furniture_Floor_Mobile-Flipchart.png" alt="Mobile Flipchart"></a><br><b>Mobile Flipchart</b><br><sub>2 types · 12 params · 0 formulas</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Office-Cabinet-NWT-0714.rfa"><img src="docs/img/NLX_Furniture_Floor_Office-Cabinet-NWT-0714.png" alt="Office Cabinet NWT 0714"></a><br><b>Office Cabinet NWT 0714</b><br><sub>2 types · 7 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Platform-Trolley.rfa"><img src="docs/img/NLX_Furniture_Floor_Platform-Trolley.png" alt="Platform Trolley"></a><br><b>Platform Trolley</b><br><sub>2 types · 8 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Portable-Display-Stand.rfa"><img src="docs/img/NLX_Furniture_Floor_Portable-Display-Stand.png" alt="Portable Display Stand"></a><br><b>Portable Display Stand</b><br><sub>1 types · 4 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Pouf.rfa"><img src="docs/img/NLX_Furniture_Floor_Pouf.png" alt="Pouf"></a><br><b>Pouf</b><br><sub>1 types · 12 params · 0 formulas</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Reception-Desk-1600.rfa"><img src="docs/img/NLX_Furniture_Floor_Reception-Desk-1600.png" alt="Reception Desk 1600"></a><br><b>Reception Desk 1600</b><br><sub>1 types · 9 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Reception-Desk-L-Shaped.rfa"><img src="docs/img/NLX_Furniture_Floor_Reception-Desk-L-Shaped.png" alt="Reception Desk L Shaped"></a><br><b>Reception Desk L Shaped</b><br><sub>2 types · 42 params · 14 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Rug-Parametric.rfa"><img src="docs/img/NLX_Furniture_Floor_Rug-Parametric.png" alt="Rug Parametric"></a><br><b>Rug Parametric</b><br><sub>7 types · 17 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Shelving-MS-Pro.rfa"><img src="docs/img/NLX_Furniture_Floor_Shelving-MS-Pro.png" alt="Shelving MS Pro"></a><br><b>Shelving MS Pro</b><br><sub>3 types · 17 params · 0 formulas</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Shelving-Unit-Parametric.rfa"><img src="docs/img/NLX_Furniture_Floor_Shelving-Unit-Parametric.png" alt="Shelving Unit Parametric"></a><br><b>Shelving Unit Parametric</b><br><sub>20 types · 40 params · 26 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Shelving-Warehouse.rfa"><img src="docs/img/NLX_Furniture_Floor_Shelving-Warehouse.png" alt="Shelving Warehouse"></a><br><b>Shelving Warehouse</b><br><sub>2 types · 17 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_Sofa-Corner-Modular.rfa"><img src="docs/img/NLX_Furniture_Floor_Sofa-Corner-Modular.png" alt="Sofa Corner Modular"></a><br><b>Sofa Corner Modular</b><br><sub>1 types · 28 params · 5 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_TV-Console-Parametric.rfa"><img src="docs/img/NLX_Furniture_Floor_TV-Console-Parametric.png" alt="TV Console Parametric"></a><br><b>TV Console Parametric</b><br><sub>1 types · 25 params · 4 formulas</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Floor_WC-Frame-Cladding-With-Doors.rfa"><img src="docs/img/NLX_Furniture_Floor_WC-Frame-Cladding-With-Doors.png" alt="WC Frame Cladding With Doors"></a><br><b>WC Frame Cladding With Doors</b><br><sub>1 types · 7 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Wall_Bookcase-Modular.rfa"><img src="docs/img/NLX_Furniture_Wall_Bookcase-Modular.png" alt="Bookcase Modular"></a><br><b>Bookcase Modular</b><br><sub>2 types · 27 params · 7 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Wall_Mirror-Rounded.rfa"><img src="docs/img/NLX_Furniture_Wall_Mirror-Rounded.png" alt="Mirror Rounded"></a><br><b>Mirror Rounded</b><br><sub>1 types · 6 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Furniture/NLX_Furniture_Wall_Vanity-Worktop.rfa"><img src="docs/img/NLX_Furniture_Wall_Vanity-Worktop.png" alt="Vanity Worktop"></a><br><b>Vanity Worktop</b><br><sub>1 types · 4 params · 0 formulas</sub></td>
</tr>
</table>

### Laboratory furniture and equipment (11)

<table>
<tr>
<td width="25%" valign="top"><a href="families/Laboratory/NLX_Furniture_Floor_Drying-Cabinet.rfa"><img src="docs/img/NLX_Furniture_Floor_Drying-Cabinet.png" alt="Drying Cabinet"></a><br><b>Drying Cabinet</b><br><sub>2 types · 8 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Laboratory/NLX_Furniture_Floor_Glassware-Cabinet.rfa"><img src="docs/img/NLX_Furniture_Floor_Glassware-Cabinet.png" alt="Glassware Cabinet"></a><br><b>Glassware Cabinet</b><br><sub>2 types · 11 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Laboratory/NLX_Furniture_Floor_Lab-Bench.rfa"><img src="docs/img/NLX_Furniture_Floor_Lab-Bench.png" alt="Lab Bench"></a><br><b>Lab Bench</b><br><sub>1 types · 28 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Laboratory/NLX_Furniture_Floor_Lab-Stool.rfa"><img src="docs/img/NLX_Furniture_Floor_Lab-Stool.png" alt="Lab Stool"></a><br><b>Lab Stool</b><br><sub>2 types · 8 params · 0 formulas</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><a href="families/Laboratory/NLX_Furniture_Floor_Laminar-Flow-Cabinet.rfa"><img src="docs/img/NLX_Furniture_Floor_Laminar-Flow-Cabinet.png" alt="Laminar Flow Cabinet"></a><br><b>Laminar Flow Cabinet</b><br><sub>2 types · 6 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Laboratory/NLX_Furniture_Floor_Shelving-ST-12.rfa"><img src="docs/img/NLX_Furniture_Floor_Shelving-ST-12.png" alt="Shelving ST 12"></a><br><b>Shelving ST 12</b><br><sub>2 types · 9 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Laboratory/NLX_Furniture_Floor_Tasting-Booth.rfa"><img src="docs/img/NLX_Furniture_Floor_Tasting-Booth.png" alt="Tasting Booth"></a><br><b>Tasting Booth</b><br><sub>2 types · 13 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Laboratory/NLX_Generic_Floor_Balance-Table-LK-600.rfa"><img src="docs/img/NLX_Generic_Floor_Balance-Table-LK-600.png" alt="Balance Table LK 600"></a><br><b>Balance Table LK 600</b><br><sub>2 types · 10 params · 0 formulas</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><a href="families/Laboratory/NLX_Generic_Floor_Fume-Hood-LK-1500.rfa"><img src="docs/img/NLX_Generic_Floor_Fume-Hood-LK-1500.png" alt="Fume Hood LK 1500"></a><br><b>Fume Hood LK 1500</b><br><sub>2 types · 8 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Laboratory/NLX_Generic_Floor_Reagent-Cabinet-LK-600.rfa"><img src="docs/img/NLX_Generic_Floor_Reagent-Cabinet-LK-600.png" alt="Reagent Cabinet LK 600"></a><br><b>Reagent Cabinet LK 600</b><br><sub>1 types · 15 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Laboratory/NLX_Generic_Floor_Shelf-Table-1500.rfa"><img src="docs/img/NLX_Generic_Floor_Shelf-Table-1500.png" alt="Shelf Table 1500"></a><br><b>Shelf Table 1500</b><br><sub>2 types · 7 params · 0 formulas</sub></td>
</tr>
</table>

### Interior wall panels (4)

<table>
<tr>
<td width="25%" valign="top"><a href="families/Interior-Panels/NLX_Furniture_Face_Soft-Wall-Panel.rfa"><img src="docs/img/NLX_Furniture_Face_Soft-Wall-Panel.png" alt="Soft Wall Panel"></a><br><b>Soft Wall Panel</b><br><sub>1 types · 17 params · 1 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Interior-Panels/NLX_Furniture_Wall_Panel-Vertical-Joints.rfa"><img src="docs/img/NLX_Furniture_Wall_Panel-Vertical-Joints.png" alt="Panel Vertical Joints"></a><br><b>Panel Vertical Joints</b><br><sub>2 types · 20 params · 13 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Interior-Panels/NLX_Generic_Floor_MDF-Panel-Linear-Light.rfa"><img src="docs/img/NLX_Generic_Floor_MDF-Panel-Linear-Light.png" alt="MDF Panel Linear Light"></a><br><b>MDF Panel Linear Light</b><br><sub>1 types · 26 params · 5 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Interior-Panels/NLX_Generic_Floor_MDF-Slat-Panel-Linear-Light.rfa"><img src="docs/img/NLX_Generic_Floor_MDF-Slat-Panel-Linear-Light.png" alt="MDF Slat Panel Linear Light"></a><br><b>MDF Slat Panel Linear Light</b><br><sub>1 types · 26 params · 5 formulas</sub></td>
</tr>
</table>

### Architecture: facade, canopy, wall-hosted elements, profiles (9)

<table>
<tr>
<td width="25%" valign="top"><a href="families/Architecture/NLX_Generic_Face_Gypsum-Box-For-WC-Frame.rfa"><img src="docs/img/NLX_Generic_Face_Gypsum-Box-For-WC-Frame.png" alt="Gypsum Box For WC Frame"></a><br><b>Gypsum Box For WC Frame</b><br><sub>2 types · 12 params · 3 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Architecture/NLX_Generic_Level_Entrance-Canopy.rfa"><img src="docs/img/NLX_Generic_Level_Entrance-Canopy.png" alt="Entrance Canopy"></a><br><b>Entrance Canopy</b><br><sub>1 types · 2 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Architecture/NLX_Generic_Level_Facade-Expanded-Metal-Screen.rfa"><img src="docs/img/NLX_Generic_Level_Facade-Expanded-Metal-Screen.png" alt="Facade Expanded Metal Screen"></a><br><b>Facade Expanded Metal Screen</b><br><sub>0 types · 15 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Architecture/NLX_Generic_Wall_Decor-Grille-1500.rfa"><img src="docs/img/NLX_Generic_Wall_Decor-Grille-1500.png" alt="Decor Grille 1500"></a><br><b>Decor Grille 1500</b><br><sub>1 types · 5 params · 0 formulas</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><a href="families/Architecture/NLX_Generic_Wall_Decor-Grille-3570.rfa"><img src="docs/img/NLX_Generic_Wall_Decor-Grille-3570.png" alt="Decor Grille 3570"></a><br><b>Decor Grille 3570</b><br><sub>2 types · 5 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Architecture/NLX_Generic_Wall_Logo-Sign-800.rfa"><img src="docs/img/NLX_Generic_Wall_Logo-Sign-800.png" alt="Logo Sign 800"></a><br><b>Logo Sign 800</b><br><sub>1 types · 2 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Architecture/NLX_Generic_Wall_Parametric-Frame.rfa"><img src="docs/img/NLX_Generic_Wall_Parametric-Frame.png" alt="Parametric Frame"></a><br><b>Parametric Frame</b><br><sub>1 types · 6 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Architecture/NLX_Profile_Cornice-3-Step.rfa"><img src="docs/img/NLX_Profile_Cornice-3-Step.png" alt="Cornice 3 Step"></a><br><b>Cornice 3 Step</b><br><sub>0 types · 0 params · 0 formulas</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><a href="families/Architecture/NLX_Profile_Wall-Cap-450.rfa"><img src="docs/img/NLX_Profile_Wall-Cap-450.png" alt="Wall Cap 450"></a><br><b>Wall Cap 450</b><br><sub>3 types · 0 params · 0 formulas</sub></td>
</tr>
</table>

### Plumbing (4)

<table>
<tr>
<td width="25%" valign="top"><a href="families/Plumbing/NLX_Equipment_Wall_Mirror-A40-With-Tube-Rails.rfa"><img src="docs/img/NLX_Equipment_Wall_Mirror-A40-With-Tube-Rails.png" alt="Mirror A40 With Tube Rails"></a><br><b>Mirror A40 With Tube Rails</b><br><sub>2 types · 33 params · 21 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Plumbing/NLX_Plumbing_Face_Stone-Basin-Bowl.rfa"><img src="docs/img/NLX_Plumbing_Face_Stone-Basin-Bowl.png" alt="Stone Basin Bowl"></a><br><b>Stone Basin Bowl</b><br><sub>1 types · 0 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Plumbing/NLX_Plumbing_Wall_Acrylic-Basin-In-Worktop.rfa"><img src="docs/img/NLX_Plumbing_Wall_Acrylic-Basin-In-Worktop.png" alt="Acrylic Basin In Worktop"></a><br><b>Acrylic Basin In Worktop</b><br><sub>3 types · 9 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Plumbing/NLX_Plumbing_Wall_Water-Outlets-And-Drain.rfa"><img src="docs/img/NLX_Plumbing_Wall_Water-Outlets-And-Drain.png" alt="Water Outlets And Drain"></a><br><b>Water Outlets And Drain</b><br><sub>3 types · 9 params · 0 formulas</sub></td>
</tr>
</table>

### Lighting (1)

<table>
<tr>
<td width="25%" valign="top"><a href="families/Lighting/NLX_Lighting_Ceiling_Recessed-Track-With-Spots.rfa"><img src="docs/img/NLX_Lighting_Ceiling_Recessed-Track-With-Spots.png" alt="Recessed Track With Spots"></a><br><b>Recessed Track With Spots</b><br><sub>1 types · 11 params · 2 formulas</sub></td>
</tr>
</table>

### Annotation: tags and title blocks (4)

<table>
<tr>
<td width="25%" valign="top"><a href="families/Annotation/NLX_Tag_Room.rfa"><img src="docs/img/NLX_Tag_Room.png" alt="Room"></a><br><b>Room</b><br><sub>3 types · 3 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Annotation/NLX_Tag_Room-Card-IL.rfa"><img src="docs/img/NLX_Tag_Room-Card-IL.png" alt="Room Card IL"></a><br><b>Room Card IL</b><br><sub>1 types · 5 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Annotation/NLX_TitleBlock_A0-With-Table.rfa"><img src="docs/img/NLX_TitleBlock_A0-With-Table.png" alt="A0 With Table"></a><br><b>A0 With Table</b><br><sub>2 types · 17 params · 3 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Annotation/NLX_TitleBlock_A4.rfa"><img src="docs/img/NLX_TitleBlock_A4.png" alt="A4"></a><br><b>A4</b><br><sub>1 types · 0 params · 0 formulas</sub></td>
</tr>
</table>

### Nested components (shared building blocks) (6)

<table>
<tr>
<td width="25%" valign="top"><a href="families/Components/NLX_Casework_Wall_Parametric-Box.rfa"><img src="docs/img/NLX_Casework_Wall_Parametric-Box.png" alt="Parametric Box"></a><br><b>Parametric Box</b><br><sub>2 types · 7 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Components/NLX_Furniture_Component_Drawer.rfa"><img src="docs/img/NLX_Furniture_Component_Drawer.png" alt="Drawer"></a><br><b>Drawer</b><br><sub>1 types · 18 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Components/NLX_Furniture_Component_Drawer-Carcass.rfa"><img src="docs/img/NLX_Furniture_Component_Drawer-Carcass.png" alt="Drawer Carcass"></a><br><b>Drawer Carcass</b><br><sub>1 types · 20 params · 0 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Components/NLX_Furniture_Component_Handle.rfa"><img src="docs/img/NLX_Furniture_Component_Handle.png" alt="Handle"></a><br><b>Handle</b><br><sub>1 types · 9 params · 1 formulas</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><a href="families/Components/NLX_Furniture_Component_Seat.rfa"><img src="docs/img/NLX_Furniture_Component_Seat.png" alt="Seat"></a><br><b>Seat</b><br><sub>1 types · 12 params · 2 formulas</sub></td>
<td width="25%" valign="top"><a href="families/Components/NLX_Furniture_Component_Shelf-Array.rfa"><img src="docs/img/NLX_Furniture_Component_Shelf-Array.png" alt="Shelf Array"></a><br><b>Shelf Array</b><br><sub>3 types · 7 params · 1 formulas</sub></td>
</tr>
</table>

## Israeli submission sheet (גרמושקה)

A permit submission sheet in the Israeli format, drawn in Revit for a 7-storey residential building (final project of the Revit 2026 course at ECI): site and ground floor plan on the survey, typical floor and roof plans, two sections and four elevations, all labelled in Hebrew.

[![Submission sheet, 7-storey residential building](docs/img/Submission-sheet_residential-7-storey.jpg)](docs/Submission-sheet_residential-7-storey.pdf)

[Open the sheet as PDF](docs/Submission-sheet_residential-7-storey.pdf)

## Standard

**File naming:** `NLX_<Category>_<Host>_<Description>[_<Size>]`

| Field | Values |
|---|---|
| `NLX` | author code |
| Category | `Furniture`, `Casework`, `Generic`, `Plumbing`, `Lighting`, `Equipment`, `Profile`, `Tag`, `TitleBlock` |
| Host | `Floor`, `Wall`, `Ceiling`, `Face`, `Level`, `WorkPlane`, `Component` (nested part) — omitted for 2D families |
| Description | English, words joined with hyphens |

**Parameters:** English names, element first and property last (`Drawer Height`, `Worktop Material`), visibility switches start with `Show` (`Show Back Panel`). Sizes are type parameters; materials are exposed as parameters, not hard-coded.

**Types** carry the real sizes (`Wall Cabinet 600x300x700, 2 door, bottom 1450`) so the family schedules without extra input.

**Previews:** every 3D family has an `NLX_Preview` isometric view used as the file thumbnail.

Full parameter tables with formulas: [docs/PARAMETERS.md](docs/PARAMETERS.md).

## Compatibility and known limits

- Files are saved in **Revit 2026**. Revit cannot save to an older version; a 2025 set exists and older versions can be rebuilt on request.
- Units: metric (mm).
- 111 shared parameters in 4 families keep their original Russian names: they are bound to a shared parameter file used by project schedules and cannot be renamed in place.
- Material names and a few nested annotation symbols are still in Russian.
- These are portfolio samples from live projects and a study set, not a manufacturer-certified library.

## What I do

Parametric families from a manufacturer catalogue, drawings or a sketch; type catalogues; showcase templates with schedules; nested and shared components; tags and title blocks; clean-up and standardisation of existing libraries; pyRevit / Dynamo automation around family production.

Contact: [github.com/Neoluxer](https://github.com/Neoluxer)
