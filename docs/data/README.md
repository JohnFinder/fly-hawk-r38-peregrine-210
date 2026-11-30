# R38 numerical records

| Record | Method and scope |
| --- | --- |
| [CAD verification](cad-verification-summary.json) | Geometry, closure, interference and control-linkage checks on the R38 source assembly. |
| [FDM slicing, mass and inertia](fdm-slicing-mass-and-inertia.json) | OrcaSlicer part estimates and a modeled mass budget. The STL hashes correspond to the meshes in [the parts manifest](../../models/parts-manifest.csv). |
| [Modeled cruise and range](modeled-range-and-cruise.json) | Cruise-model scenarios and input assumptions. |
| [VTOL and hover](vtol-6dof-and-hover.json) | Scenario summaries with links to [MuJoCo trajectories](trajectories/) in each scenario's `tracePath` field. |
| [Hover CFD](hover-cfd/) | FieldCraft inputs, outputs and provenance for the R38 reference mesh. |
| [Structural analysis](structural-analysis-and-fea.json) | Finite element calculations and analytical checks. |
| [Verification gates](verification-gates.json) | Recorded CAD fit status and open physical and aerodynamic validation items. |

See the [engineering evidence](../evidence.md) for a readable summary. Original simulator fields and units are retained wherever possible. Lab service identifiers and local file references were removed or replaced with paths that work in this release.
