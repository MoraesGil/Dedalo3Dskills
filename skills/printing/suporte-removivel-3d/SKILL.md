---
name: suporte-removivel-3d
description: Tune removable FDM supports under overhangs in saved Orca/Bambu-family 3MF projects. Adjust top interface layers, top Z gap, interface line spacing and lateral XY clearance. Use Prender3D for a close-fitting side brace.
license: MIT
---

# Tune removable support under an overhang

[English guide](README.md) · [Guia em português](README.pt-BR.md)

Use this workflow when support carries an overhang and the nearby sidewall should stay clear. Start with the saved project's printer, nozzle, filament pair, layer height and support settings. Identify the face the support must carry and the wall it should clear. If the requested support must restrain the part sideways like a small clip, switch to **Prender3D**.

## Four controls in the tutorial

| Control | What the instructor demonstrates | What to inspect |
| --- | --- | --- |
| Top interface layers (`support_interface_top_layers`), 00:04–00:25 | Start with 3 top layers. Try 5 for a more continuous underside. The instructor reports stronger adhesion with 5. | Trace the interface directly under the overhang. Compare underside finish and removal force on a sample. |
| Top Z distance (`support_top_z_distance`), 00:27–00:42 | Use one object layer height as the starting clearance above the support. The later screen shows 0.16 mm at the top and 0.20 mm at the bottom. | Match the top gap to the local layer height and check the sliced layers. Keep the bottom gap independent. |
| Top interface spacing (`support_interface_spacing`), 00:44–01:08 | Change the space between adjacent interface lines from 0.50 to 0 mm to form a solid roof. The vertical clearance stays active. | Inspect the filled interface and the air gap above it separately. |
| Support/object XY distance (`support_object_xy_distance`), 01:20–01:39 | Change lateral clearance from 0.35 to 0.60 mm to keep ordinary support away from a sidewall. | Follow the wall on several layers. Check that the support still reaches under narrow ledges. |

The settings panel at **01:24** shows all four choices together. Use them as candidates for the part and materials at hand. A soluble or dissimilar-material interface can require a different Z gap. Keep an already calibrated interface unless the job calls for changing it. [Original tutorial](https://www.instagram.com/reel/DfsvXJqxkfB/) · [OrcaSlicer support controls](https://github.com/OrcaSlicer/OrcaSlicer/wiki/support_settings_advanced)

## Prepare and verify

1. Slice the unchanged project for comparison. Apply the candidate to the intended object. When a project contains ordinary supports and retention, check the per-object overrides before changing the project process. If both functions share an object and the engine cannot set their lateral gaps independently, keep its retention clearance and place or block ordinary supports locally.
2. Tune one control at a time when diagnosing a mark or a rough underside. Save the editable 3MF and slice the affected plate with the target engine. Inspect support coverage, the last interface layer, the first object layer above it, and lateral clearance using extruded line widths. Check that nearby joints and openings stay clear.
3. Deliver the saved 3MF when preparing a part. Report the settings and the observed paths. A physical sample with the same material, orientation and process establishes whether the support releases cleanly and what finish it leaves.

## For a retaining clip

For a retaining job, use the sibling skill `prender-3d`. If it is missing, install it with `npx skills@latest add MoraesGil/Dedalo3Dskills --skill prender-3d`. Ordinary overhang support works independently.

Use native Prender3D support beside the designated fixed wall, above the first layer. Set a reviewed object-level XY clearance that lets the support restrain sideways motion and still release. Exclude the tutorial's 0.60 mm from the retaining object. The first-layer gap and the blocker margin are separate controls. Check the support and interface extrusion widths for reach and overlap at the allowed contact zones. If they leave the part free to move or overlap the wall, adjust and re-slice. Confirm holding and release without fusion on a physical sample.

```text
Carry an overhang → tune the interface → check the wall clearance
Restrain a sidewall → use Prender3D → check reach, release and protected features
```
