# Lumora

BetterRTX-style **hardware ray tracing** for Minecraft: Java Edition (26.2, Vulkan backend, Fabric).

Lumora is a fork of **CausticaLM** (cmderli/CausticaLM), which is a fork of **Caustica** (ComfyFluffy/Caustica).
It keeps their Vulkan hardware path tracer, DLSS Ray Reconstruction, NRD / built-in denoiser (AMD and Intel
supported) and volumetric clouds, and adds what BetterRTX has and they do not.

## What Lumora adds

| Feature | Where |
|---|---|
| **Ray-traced volumetric light**: sun shafts through leaves, windows and cave openings, height-falloff haze that thickens near sea level and in caves, warm glow around the sun, sky glow that switches off under roofs | `shaders/pipelines/world/volumetrics.slang` (new), hooked into `indirect.rgen.slang` |
| **BetterRTX colour look**: deeper shadows, warmer sunlight, cool-teal shadows / warm highlights, slightly stronger bloom | `src/main/resources/caustica/color/looks/default/` (`look.json`, `lmt.bin`) |
| Darker caves and interiors at the same exposure, brighter torches and lanterns, bluer and brighter moonlit nights | `look.json` (exposure curve, lighting) |
| Clearer turquoise water | `shaders/pipelines/world/medium.slang` |
| Slightly softer sun shadows | `look.json` (`sunAngularRadiusDegrees`) |

The original CausticaLM look is kept in `looks/causticalm_original/` if you want to switch back.

## Build it (no programming tools needed on your PC)

1. Make a free GitHub account, then create a **new empty repository** (for example `lumora`).
2. On the repository page click **uploading an existing file** and drag in the contents of this folder
   (or use GitHub Desktop: clone the empty repository, copy these files in, commit, push).
3. Open the **Actions** tab, allow workflows if asked, pick **Build Lumora**, then **Run workflow**.
4. After it finishes (about 10-20 minutes), open the run and download **lumora-mod-jar**.
   Unzip it to get `lumora-0.1.3-lumora.1.jar`.

If the build fails, open the failed step, copy the red error text and send it back for a fix.

## Install

1. Minecraft **26.2** with **Fabric Loader 0.19.3+**, **Fabric API**, and **Java 25**.
2. Put the Lumora jar in `mods`. **Remove any other Caustica / Caustica RTX / CausticaLM jar** (same mod id).
3. Options > Video Settings > Graphics API: **Prefer Vulkan**, then restart the game.
4. Add a LabPBR resource pack (for example SPBR or VanitasPBR) at the top of the resource pack list.
5. Video Settings has Caustica's renderer options. NVIDIA RTX: use DLSS Ray Reconstruction.
   AMD / Intel: the NRD or built-in denoiser is used automatically.

Requires a GPU and driver with Vulkan ray tracing support.

## Tuning the volumetric light

All values are at the top of `shaders/pipelines/world/volumetrics.slang`:
`VOL_DENSITY_SEA` (haze amount), `VOL_HEIGHT_FALLOFF`, `VOL_FORWARD_G` / `VOL_FORWARD_WEIGHT` (sun shaft and glow
strength), `VOL_AMBIENT_STRENGTH`, `VOL_LIGHT_SAMPLES` (quality vs FPS), `VOL_ENABLED` (off switch).
Change a value, commit, and re-run the workflow.

## Status

Experimental and not yet run in game. Built on alpha software. Expect bugs.

## License

LGPL-3.0-or-later, like Caustica and CausticaLM (see `LICENSE.md`, `COPYING`, `COPYING.LESSER`).
Lumora's changes are listed in `LUMORA_CHANGES.md`. NVIDIA DLSS / NRD components keep their own terms
(see `THIRD_PARTY_NOTICES.md`). Not affiliated with Mojang, Microsoft, NVIDIA, BetterRTX, Caustica or CausticaLM.
