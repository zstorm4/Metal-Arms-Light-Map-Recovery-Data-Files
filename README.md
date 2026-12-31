# Metal Arms: Light Map Recovery Data Files

Data that puts back what Metal Arms' compiled Xbox mst file (`mettlearms_xb.mst`) no longer holds about how each
world's lightmaps and vertex colours were baked: the lightmap-only lights and the sky, which surfaces blocked light,
the source's triangle order, the art's vertex colours, and more. With it, a world decompiled from the retail mst
and baked again in pasm (the studio's 2003 asset compiler) comes out as retail's: all 58 worlds' 2,004 lightmap textures (`.tga`) byte
for byte, and every vertex colour pasm's bake computes, on vertex-lit surfaces and placed objects alike. Only the bytes pasm
writes from memory it never cleared differ (UNPASM's README, "How close it comes to retail", lists them).

It is read by [UNPASM](https://github.com/zstorm4/UNPASM), which downloads the newest commit of this repository at
runtime, and it is shared with other projects.

| Folder | What |
|---|---|
| `Worlds/<world>.txt` | one file per world: 44 campaign worlds and 14 multiplayer worlds (`we01`-`we15`) |
| `Worlds/we16multi16.txt` | the multiplayer level only the English, French and German GameCube discs have: its lights and the studio's source triangles, as differences from unpasm's decompile of the disc (needs unpasm v2026.12.31 or later; `unpasm --gc` adds it to an Xbox output) |
| `Worlds/E3/<world>.txt` | the same for the two levels of the E3 2003 Xbox mst (`wfhu_droid`: the retail level's lights; `we_e3_01`: the ambient floor only) |
| `Tables/pasmlayout.csv` | the folder of pasm's local folder each decompiled file goes to |
| `Tables/lmpass.csv` | meshes retail's bake let light through, and the mask copy that does it |
| `Tables/lmtexel.csv` | the colour of a mask texture's top-left texel, the one texel pasm's lightmapper reads |
| `Tables/standins.csv` | placed meshes the mst lacks, written as the mesh the game draws there |
| `Tables/standinrecipes.csv` | the stand-ins built from a recipe in `Meshes/standin_<mesh>.txt` (Reactor 1's older `gormpmain1`, Repair 1's door, Research 1's Rat) |
| `Tables/blenderlayout.csv` | an alternate folder tree for the textures, for Vissova's Ape Library (unpasm `--layout blender`) |
| `Meshes/<mesh>.txt` | not lightmaps: the source order of a mesh's triangles, so that pasm compiles the mesh to retail's bytes (apart from its memory bytes) |
| `Animations/retail_xbox.txt` | not lightmaps: what unpasm's search found for each of the retail Xbox mst's 588 animations, so that it rebuilds all 588 as 30 fps output, without searching, that pasm compiles to retail's bytes |

`FORMAT.txt` describes every line type, where each file came from, and the whole pipeline.

Nothing here is game data copied from the mst: it is settings, light lists, triangle lists and small tables.
A world file is used only for the retail world whose SHA-256 its `#! sha256` line names.

These are the clean published copies: the development copies also hold the work notes (why each line is there, which
pasm bakes proved it, and the scores). unpasm reads no note but the header, so both give the same `.wld` and `.aid`
byte for byte.
