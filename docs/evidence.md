# R38 engineering evidence

This record describes the Fly Hawk V05 R38 Peregrine-210 configuration. The mass budget, aerodynamic analysis, six-degree-of-freedom flight simulation and structural analysis refer to the same R38 design. The physical validation items at the end of this document remain open.

## Geometry and CAD checks

| Parameter | Recorded result |
| --- | ---: |
| Wingspan | 2.100 m |
| Reference wing area | 0.4213 m² |
| Aspect ratio | 10.47 |
| Mean aerodynamic chord (MAC) | 0.2902 m |
| Design sweep | 23.1° |
| Closed CAD solids | 418 |
| Recorded feature errors | 0 |
| Candidate CAD body pairs checked | 778 |
| Overlaps above the 0.05 mm³ reporting threshold | 0 |
| Cable-routing probe points | 3,869 |
| Probe intersections with the outer mold line | 0 |
| Control-linkage drive checks | 12 across four chains |

The linkage audit exercised port and starboard elevons and rudders at −20°, 0° and +20°. The design uses flat-printed PPS-CF spars and bridges. The wing I-beam design uses three sections with a stepped 42 mm scarf joint and M3 fasteners arranged in double shear.

## FDM and mass budget

OrcaSlicer 2.5.2 completed all 41 part groups in the slicing study. The quantities total 70 pieces. Masses below are slicer estimates. Material subtotals are independently rounded.

| Material | Role in the design | Pieces | Net mass |
| --- | --- | ---: | ---: |
| LW-ASA | Shells, skins and other light parts | 42 | 607.39 g |
| PPS-CF | Spars and carry-through structure | 10 | 433.44 g |
| PA6-CF | Selected load-bearing parts, including the motor firewalls | 12 | 169.74 g |
| TPU 95A | Flexible wing tips and landing feet | 6 | 38.26 g |
| **Net FDM parts** | | **70** | **1,248.81 g** |

| Mass-budget item | Estimate |
| --- | ---: |
| Removable FDM support material | 71.22 g |
| Clear-resin windshield | 14.23 g |
| Pultruded carbon-fiber tubes | 0.00 g |
| Propulsion equipment | 874.00 g |
| Avionics, servos and wiring | 365.00 g |
| Fasteners, adhesive and trim | 127.60 g |
| Battery pack | 3,210.00 g |
| Dry airframe and systems | 2,629.64 g |
| **All-up mass** | **5.8396 kg** |

The modeled untrimmed center of gravity was at CAD station X = 257.60 mm, with a static margin of 7.39% of MAC. Moving the battery 13.77 mm forward within the ±20 mm rail travel moved the modeled center of gravity to X = 250.03 mm, with a static margin of 10.0% of MAC. These stations use the CAD coordinate system. Weigh the assembled model and measure its installed center of gravity before using the mass model to assess flight conditions.

## Cruise performance model

The modeled installation used a flat, two-layer 10S4P pack built around 40 Molicel INR-21700-M65A cells. The budget used 920 Wh minimum and 936 Wh typical nominal energy. The reference propulsion configuration used two Scorpion HKIV-4025 KV520 motors, two Castle Edge Lite HV 40A controllers and APC 13×10E propellers.

In still air at 1.225 kg/m³ air density, the modeled cruise point was 21.75 m/s and 236.11 W at the loaded battery bus, with 35.07 V and 6.73 A. The model allocated 630.4 Wh to cruise using the minimum nominal pack rating. The resulting distances are cruise-model estimates.

| Model condition | Minimum-rated pack | Typical-rated pack |
| --- | ---: | ---: |
| Still air, 1.225 kg/m³ | 209.05 km | 212.87 km |
| 2 m/s headwind, 1.15 kg/m³ | 191.91 km | 195.41 km |
| 2 m/s headwind, 1.225 kg/m³ | 186.11 km | 189.51 km |
| 2 m/s headwind, 1.25 kg/m³ | 184.19 km | 187.56 km |
| 3 m/s headwind, 1.25 kg/m³ | 174.86 km | 178.06 km |

The headwind cases also include the model's 2% path allowance. The separate six-degree-of-freedom simulation uses its own flight and power assumptions.

## Hover CFD and VTOL simulation

The R88 FieldCraft hover cases returned a modeled installed vertical thrust retention of 73.30–73.87%. Using 73.30% and the low-charge propulsion model at 3.45 V per cell, the estimated installed thrust-to-weight ratio was 1.135. The conservative 70.9% retention case gave 1.098.

MuJoCo 3.3.7 completed the simulated mission with four feet in contact in four of five cases. Simulated takeoff, transitions and landing used 11.16–12.11 Wh across the completed cases.

| Case | Simulated result |
| --- | --- |
| Nominal center of gravity in still air | Completed |
| Nominal center of gravity, 2 m/s headwind and 1 m/s crosswind gust | Completed |
| Nominal center of gravity with 70.9% retention, 2 m/s headwind and 1.25 kg/m³ air density | Completed |
| Center of gravity 10 mm forward of the trimmed model, 2 m/s headwind | Failed to return to hover |
| Center of gravity 12 mm aft of the trimmed model, 2 m/s headwind | Completed |

## Structural analysis

The FieldCraft linear-static cases include the +6 g ultimate flight load, a 3 g asymmetric two-foot landing and a motor firewall case at 1.5 times static thrust. The lowest calculated peak safety factor among the six finite element analysis (FEA) cases was 2.24 for the fin spar, against a design target of 1.50.

| Modeled component | Peak safety factor |
| --- | ---: |
| PPS-CF main I-beam spar | 3.33 |
| PPS-CF carry-through bridge | 8.83 |
| PPS-CF fin core spar | 2.24 |
| PA6-CF motor firewall | 13.92 |
| PA6-CF forward battery bulkhead (F2) | 8.35 |
| LW-ASA wing skin | 28.09 |

## Physical validation remaining

- Weigh trial prints, check fit and measure the installed center of gravity and all-up mass.
- Verify printed joints and load paths with physical loading.
- Measure installed static thrust and thermal performance at the intended low-charge condition.
- Validate transition and landing with controlled test flights, and use flight measurements to check the cruise model.

See the [numerical data](data/) and [analysis figures](../images/) for the supporting records.
