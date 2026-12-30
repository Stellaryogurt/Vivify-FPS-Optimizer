# Vivify FPS Optimizer

A Quest build of Vivify 0.17.1 with an optional FPS optimizer. The optimizer cuts per-frame work and does not lower the resolution. It uses the same mod id (`vivify`) and the same maps, so it replaces the normal Vivify mod.

## Download

Download `Vivify-v0.17.1-FPS-Optimizer.qmod` from the [Releases](../../releases) page.

## Requirements

- Beat Saber 1.40.8_7379 (Quest)
- beatsaber-hook, custom-types, custom-json-data, tracks, songcore, bsml, paper2_scotland2, metacore, web-utils, graphicstweaks

## Install

1. Install all required mods.
2. Install `Vivify-v0.17.1-FPS-Optimizer.qmod` with QuestPatcher or BDManager.
3. Start Beat Saber.

## Toggle

**Mod Settings -> Vivify -> Performance -> FPS Optimizer**

- Default: **on**.
- Set it to **off** to get the original behavior.
- The setting is saved in the config and applies without a game restart.

## What the optimizer changes (when on)

Resolution is never lowered.

1. Skips the two extra full-screen copies around map screen effects when Effect Resolution is 100%.
2. Writes prefab animation and particle speeds only when they change (pause, resume, song speed).
3. Runs AudioLink only on maps whose shaders use it, or while the bundle scan is not finished.
4. Checks fixed material features once per frame.
5. Limits Flat-Screen Effect Guard pixel readback to 3 checks per level.

## Notes

- Built from the vivify-quest source.
- If a map looks wrong, turn FPS Optimizer off and check if the problem goes away. Bug reports with the map name and log are welcome.
