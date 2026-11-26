# Lumora changes (modified 2026-11-26)

Base: cmderli/CausticaLM `main` (mod version 0.1.3), a fork of ComfyFluffy/Caustica. LGPL-3.0-or-later.

Added
- `shaders/pipelines/world/volumetrics.slang`: single-scattering volumetric light along the camera ray
  (height-falloff haze, sun/moon shadow rays through terrain and the cloud deck, two-lobe
  Henyey-Greenstein phase, sky-visibility-gated ambient scattering).
- `src/main/resources/caustica/color/looks/causticalm_original/`: copy of the upstream default look.

Modified
- `shaders/pipelines/world/indirect.rgen.slang`: imports `volumetrics`; traces the volumetric term once per
  pixel before the path loops; applies its transmittance to diffuse + specular and adds its in-scatter.
- `shaders/pipelines/world/medium.slang`: WATER_DENSITY 0.1 -> 0.075; WATER_ABSORB_FLOOR lowered.
- `src/main/resources/caustica/color/looks/default/look.json`: id `lumora-betterrtx`, packageVersion 5;
  exposure curve `-2:-3.6, 2:-2.4, 8:0.0, 15:1.0`; bloom strength 0.05 / threshold 1.5 / knee 0.35 /
  radius 1.25 / 7 levels; moon 9 lux; block emission 2800 cd/m2; airglow 0.003; stars 14;
  moonPhaseFixedFraction 0.3; sunAngularRadiusDegrees 0.75.
- `src/main/resources/caustica/color/looks/default/lmt.bin`: new 65^3 LMT = upstream LMT followed by a
  BetterRTX grade (log contrast 1.13 below / 1.05 above mid-grey, luminance-preserving warm white
  balance 1.04/1.0/0.93, split toning, saturation 1.0). Same CLUT v1 format and shaper range.
- `src/main/resources/fabric.mod.json`: display name and description (mod id unchanged: `caustica`).
- `gradle.properties`: mod_version 0.1.3-lumora.1, archives_base_name lumora.
- `.github/workflows/ci.yml`: renamed, manual `workflow_dispatch` trigger, artifact name `lumora-mod-jar`.
- `README.md`: replaced with Lumora documentation.
