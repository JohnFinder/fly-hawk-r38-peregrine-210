# Fly Hawk R38 Peregrine-210 VTOL

Peregrine-210 is a twin-motor, 2.10 m wingspan RC tailsitter designed around a segmented, 3D-printed airframe. R38 uses a swept wing with upturned flexible tips, streamlined motor nacelles and swept twin fins. Its primary structure uses printed PPS-CF I-beam spars, carry-through bridges and fin spars in place of pultruded carbon-fiber tubes.

![Fly Hawk R38 in an oblique exterior view](images/r38-perspective.png)

## Download the models

| Location | Contents |
| --- | --- |
| [Part STLs](models/parts/) | The 41 print-oriented STL meshes used for the R38 slicing study. The documented quantities add up to 70 printed pieces. |
| [Reference exterior STL](models/reference/r38-exterior-reference-mm.stl) | An assembled outer-envelope mesh for visualization and dimensional reference. Use the individual part STLs for slicing. |
| [Clear windshield STL](models/resin/r38-windshield-mm.stl) | A separate resin geometry export in millimeters, aligned to the assembly. Resin slicing and physical fit are unverified. |
| [Engineering evidence](docs/evidence.md) | CAD checks, slicing estimates, flight models, structural analysis and their validation status. |
| [Data](docs/data/) and [figures](images/) | English numerical summaries, design renders and analysis figures. |

## Slicer compatibility

Import the STL files in **millimeters** at 100% scale. The available files are oriented for printing. Use the [parts manifest](models/parts-manifest.csv) for material, quantity and paired-part information. Check port and starboard orientation in the design figures before slicing paired parts. In particular, the landing-foot row calls for four pieces.

The original study used **OrcaSlicer 2.5.2** with a Voron **350 × 350 × 250 mm** build volume. The largest mesh extents along each print axis were about **317.75 × 284.00 × 213.60 mm**, taken independently across the set. Check clearance for supports and adhesion features on your printer. The material plan assigns LW-ASA to shells and skins, PPS-CF and PA6-CF to selected structural parts, and TPU 95A to the flexible tips and feet. The clear windshield is included as a separate resin mesh in assembly coordinates. It sits outside the FDM mass and quantity totals.

## Revision status

R38 is a design and simulation release. The 1,248.81 g printed mass and the 5.8396 kg all-up mass come from slicing and a mass budget. The flight and load results come from computational models. Physical print weighing, structural load tests, installed center-of-gravity checks, thrust tests and flight tests remain pending in the source review.

The repository is released under the [MIT License](LICENSE).
