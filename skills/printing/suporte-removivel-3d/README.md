# Removable FDM support

Use this skill when the support must carry a ledge and leave the adjacent wall clean. The tutorial adjusts the interface under the ledge and the clearance beside the wall independently.

![Side view of a supported ledge with separate XY and Z clearances](https://github.com/MoraesGil/Dedalo3Dskills/raw/refs/heads/main/assets/previews/suporte-removivel-3d.png)

*Concept illustration. Dimensions are shown out of scale.*

> The supports leave marks on the vertical side of this bracket. Keep the underside supported and prepare an editable 3MF.

Start with the existing project. Compare 3 and 5 top interface layers, try one layer height of top Z clearance, and inspect a solid upper interface. For ordinary support, try **0.60 mm lateral XY clearance** and check how much of the ledge remains supported. The prepared 3MF keeps the adjustments editable. A small print with the intended material tells you whether the interface peels off and how the underside looks.

On a synthetic ledge, Snapmaker Orca 2.4.1 generated five top interface layers. With the other settings held constant, increasing XY from 0.35 to 0.60 mm increased the calculated edge clearance from 0.333 to 0.583 mm at heights of 5.00 and 5.16 mm. This measurement uses the extrusion widths reported by the slicer.

If the part needs a small removable clip to keep it steady, use **Prender3D**. The brace needs its own close lateral fit at the selected fixed wall. Keep the tutorial's 0.60 mm off that object. [Prender3D guide](https://github.com/MoraesGil/Dedalo3Dskills/blob/main/skills/printing/prender-3d/README.md)

[Four settings and timestamps](SKILL.md) · [Original tutorial](https://www.instagram.com/reel/DfsvXJqxkfB/) · [Skill catalog](https://github.com/MoraesGil/Dedalo3Dskills/blob/main/README.md)
