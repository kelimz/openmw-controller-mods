# OpenMW Controller and Shadow Mods

AI-GENERATED AND EXPERIMENTAL. Most implementation and documentation were generated with OpenAI Codex at the author's direction. Limited local testing; no independent audit. GPL-3.0-only for our code; vendored dependencies retain their licenses. WITHOUT ANY WARRANTY.

On Linux, set up each native helper once with `LD_PRELOAD`, then select the mods you want in OpenMW Data Files.

- **Controller Comfort 1.1.7:** controller scroll/map rollback fixes, deliberate inventory selection, corrected Map reopening, complete dialogue-topic visibility, and persistent cursor for repeated barter +/- clicks.
- **Quick Menu Names 1.1.1:** names for ten quick slots, A Use, X Assign/change, B Cancel. This release is unchanged. Its item-name ABI reader requires executable build ID 9ae172cf58a1254ca8b63da9df7079575eeba6ab; it disables that reader on other builds.
- **Indoor Shadow Occlusion 0.3.1 experimental** keeps an NPC’s shadow on the surface under their feet. It filters the extra silhouette that can fall on a road below a gate or a floor below a balcony, indoors and outdoors.

Each Linux ZIP contains source, build scripts, installation and removal instructions, and license notices. Check each README for the exact Linux x86-64 OpenMW 0.51.0 Flatpak build. Preserve existing helpers in the same `LD_PRELOAD` list. Quick Menu Names uses private engine interfaces. Controller Comfort has limited in-game checks for Map reopening, dialogue topics and barter clicks.

## Indoor Shadow Occlusion 0.3.1

| Download | Requirements |
| --- | --- |
| [Linux x86-64 build and source](https://github.com/kelimz/openmw-controller-mods/raw/refs/heads/main/Indoor-Shadow-Occlusion-0.3.1-experimental.zip) | OpenMW 0.51.0 Flatpak `f4bec41444`, OpenSceneGraph ABI 162 with float matrices and planes. |
| [OpenMW-DS source and tests](https://github.com/kelimz/openmw-controller-mods/raw/refs/heads/main/OpenMW-DS-Shadow-Occlusion-0.3.1-source.zip) | OpenMW-DS 1.5.0. Developers must rebuild the engine and package its matching shaders. See `BUILD.md` in the ZIP. |

For a Linux upgrade, close OpenMW and the launcher. Back up the old helper and settings, then replace the mod directory at the same path. Load only one copy of the shadow library. Keep `indoor_shadow_occlusion.omwscripts` enabled and restart. Use two shadow maps and enable actor or player shadows. Outdoor object and terrain shadows are optional. See the included README for first-time setup and graphics requirements.

In a scripted desktop test, a guard returning to view left a stray shadow below the walkway in 19 of 210 samples at Moonmoth and 1 of 132 at Hawkmoth with the earlier helper. The updated helper had zero detections in both repeat runs. Additional checks covered walking, stairs and 14 views across Morrowind, Tribunal and Bloodmoon. The Android renderer passed desktop shader checks and its changed sources compiled for ARM64. A physical handheld test is still pending.

The filter affects directional shadows. Overlapping actors, fast platforms, steep stairs and thin geometry can still produce artifacts. Extra rendering passes can reduce performance. See the [change history](CHANGELOG.md) for details and checksums.

Back up saves/configuration. No game assets or save files are distributed. Copyright (c) 2026 kelimz. Unofficial; not endorsed by OpenMW, Bethesda or Nexus Mods.
