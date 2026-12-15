# Stage 2 tools: scan results and engine fit (2026-12-15)

Kilo picked five repos. Each was shallow-copied into a quarantine folder on the
cloud machine (nothing built, installed or run) and checked with The Forge's Repo
Scanner. The scanner's GitHub lookup was blocked from the cloud machine, so the
"personal account" signal below is an artifact: Effekseer and Recast are
organization-owned.

| Repo | Commit scanned | License | Scan | Notes on findings |
| --- | --- | --- | --- | --- |
| jrouwe/JoltPhysics | 7eeabd2c0e | MIT | 0 high, 4 medium | Medium = binary files: three `.bin` test models in `Assets/` and the standard Android Gradle wrapper jar. Expected for this project. |
| TokisanGames/Terrain3D | ea9067bfce | MIT | Clear | — |
| effekseer/Effekseer | b5700082b4 | MIT | 0 high, 3 medium | Medium = two prebuilt Windows tools (`flatc.exe`, a model converter) and a language character list flagged for unusual characters. Don't run the bundled .exe files; use the official release builds. |
| Zylann/godot_voxel | 5c13111d45 | MIT | Clear | — |
| recastnavigation/recastnavigation | 9f4ce64458 | zlib | Clear | — |

## Engine fit: the important part

Spirited is currently built in **Unity**. Four of the five tools are made for **Godot**:

| Tool | Godot | Unity |
| --- | --- | --- |
| Jolt Physics | Built into Godot 4.4+ as a physics engine choice | No official integration; Unity uses PhysX |
| Terrain3D | Godot 4 only (GDExtension) | No. Unity has its own Terrain system |
| godot_voxel | Godot 4 only | No. Would need a custom voxel system |
| Effekseer | Plugin available | Plugin available |
| Recast/Detour | Powers Godot's navigation | Already inside Unity's NavMesh |

Options:
1. **Move Spirited to Godot 4 (C#).** Gets all five tools as intended. The
   rules code in the `Core` folders (combat, hunts, tuning, feel) is plain C# and
   moves over as-is with its 113 tests. Scenes, the player controller, camera,
   HUDs and builders are rewritten for Godot.
2. **Stay in Unity, use the Unity equivalents.** PhysX, Unity Terrain, Effekseer
   for Unity, the AI Navigation package (Recast inside), and a custom
   chunk-based destruction system that restores when the player leaves.
