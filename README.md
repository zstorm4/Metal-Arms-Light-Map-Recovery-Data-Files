# Metal Arms: Light Map Recovery Data Files

Data that puts back what Metal Arms' compiled Xbox master file (`mettlearms_xb.mst`) no longer holds about how each
world's lightmaps and vertex colours were baked: the lightmap-only lights and the sky, which surfaces blocked light,
the source's triangle order, the art's vertex colours, and more. With it, a world decompiled from the retail master
and baked again in pasm (the studio's 2003 asset compiler) comes out looking like retail's.

It is read by [UNPASM](https://github.com/zstorm4/UNPASM), which downloads the newest commit of this repository at
runtime, and it is shared with other projects.

| Folder | What |
|---|---|
| `Worlds/<world>.txt` | one file per world: 44 campaign worlds and 14 multiplayer worlds (`we01`-`we15`) |
| `Worlds/E3/<world>.txt` | the same for the two levels of the E3 2003 Xbox master (`wfhu_droid`: the retail level's lights; `we_e3_01`: the ambient floor only) |
| `Tables/pasmlayout.csv` | the folder of pasm's local folder each decompiled file goes to |
| `Tables/lmpass.csv` | meshes retail's bake let light through, and the mask copy that does it |
| `Tables/lmtexel.csv` | the colour of a mask texture's top-left texel, the one texel pasm's lightmapper reads |
| `Tables/standins.csv` | placed meshes the master lacks, written as the mesh the game draws there |
| `Tables/blenderlayout.csv` | an alternate folder tree for the textures, for a Blender project (unpasm `--layout blender`) |
| `Animations/retail_xbox.txt` | not lightmaps: what unpasm's search found for each of the retail Xbox master's 588 animations, so that it can rebuild 546 of them as 30 fps sources without searching |

`FORMAT.txt` describes every line type, where each file came from, and the whole pipeline.

Nothing here is game data copied from the master: it is settings, light lists, triangle lists and small tables.
A world file is used only for the retail world whose SHA-256 its `#! sha256` line names.

These are the clean published copies: the development copies also hold the work notes (why each line is there, which
pasm bakes proved it, and the scores). unpasm reads no note but the header, so both give the same `.wld` and `.aid`
byte for byte.
