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
- Set it to **off** to get the original behavior. The `FPS Opt:` switches below also stop acting when it is off.
- The setting is saved in the config and applies without a game restart.

## Presets

**Mod Settings -> Vivify -> Performance -> FPS Preset**

One button cycles **Performance**, **Quality** and **Ultra**. It sets the FPS Optimizer, the five `FPS Opt:` switches and Auto Effect Resolution together. The switches on screen update at once. If you change any of those switches by hand, the button shows **Custom**.

| Preset | FPS Optimizer | FPS Opt switches | Auto Effect Resolution |
|---|---|---|---|
| Performance | on | all five on | on |
| Quality | on | Skip Film Grain, Keep Game Bloom Off and Skip Empty Effects on; Fewer Map Cameras and Drop Light Effects off | on |
| Ultra | off | all off | off |

- Main view resolution and **Effect Resolution %** are not changed by a preset.
- **Ultra** gives the original Vivify look.
- **Quality** keeps map cameras and light effects, and skips only film grain, Game Bloom and empty effects.

## What the optimizer changes (when on)

Resolution is never lowered.

1. Skips the two extra full-screen copies around map screen effects when Effect Resolution is 100%.
2. Writes prefab animation and particle speeds only when they change (pause, resume, song speed).
3. Runs AudioLink only on maps whose shaders use it, or while the bundle scan is not finished.
4. Checks fixed material features once per frame.
5. Limits Flat-Screen Effect Guard pixel readback to 3 checks per level.

### Tone-down switches (Performance, each on by default)

These trade a little of the map's look for frame rate. Each has its own switch.

- **FPS Opt: Skip Film Grain** - skips film-grain screen effects at any beat.
- **FPS Opt: Keep Game Bloom Off** - the Game Bloom setting does not turn the game's bloom on.
- **FPS Opt: Skip Empty Effects** - does not draw a screen effect that only copies the picture onto itself, or whose strength is 0 (`_Color`/`_Tint` alpha, or a `_Weight`, `_Alpha`, `_Strength`, `_Intensity`, `_Fade`, `_Opacity` or `_Amount` value of 0). When no effect is left to draw, the whole effect pass is skipped.
- **FPS Opt: Drop Light Effects** - skips effects whose asset or shader name says vignette, chromatic, color grade/shift, saturation, contrast, grayscale or sepia.
- **FPS Opt: Fewer Map Cameras** - map cameras that draw into textures draw fewer frames. Quest 2: the newest 2 draw every frame and 1 older camera draws every other frame (the oldest past 24 stop). Other headsets: the newest 6 and 2 older draw (the oldest past 64 stop). Map screens update less often.

The session log prints one line per level: `Vivify FPS Optimizer: on; tone-down: ...`.

## Tips for heavy maps

- Start with the **Performance** preset. On a heavy map (for example Aether), use **This Map** or **Map Settings** for per-map values: Effect Resolution %, Auto Effect Resolution, Offscreen Culling, Far Culling (m), Note Draw Distance (m), Screen Effects, Game Bloom.
- If a needed effect disappears, turn off **FPS Opt: Drop Light Effects** or **FPS Opt: Skip Empty Effects** only.
- If a map looks wrong, choose **Ultra** (or turn FPS Optimizer off) and check if the problem goes away. Bug reports with the map name and log are welcome.

## Notes

- Built from the vivify-quest source.
- Frame rate was not measured on a headset for this build.
