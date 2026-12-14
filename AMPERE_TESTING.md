# Ampere / Zen 3 — stable 30 FPS experiment

Experimental, not a release or a claim of improved FPS. Target: RTX 3060 12 GiB, 24 GiB system RAM, Ryzen 5000 Zen 3 (verify CPU model first), Windows, 2560x1440 output, frame generation off.

## Build A and B

From a clean checkout of this branch, with the prerequisites in README installed:

```powershell
.\scripts\build-release.ps1 -TargetCpu x86-64-v3 -TargetDir "$env:LOCALAPPDATA\VodkaBuild\baseline" -SkipInstaller
Copy-Item .\dist\vodka-win64.zip "$env:LOCALAPPDATA\VodkaBuild\baseline.zip"
.\scripts\build-release.ps1 -TargetCpu znver3 -TargetDir "$env:LOCALAPPDATA\VodkaBuild\zen3" -SkipInstaller
Copy-Item .\dist\vodka-win64.zip "$env:LOCALAPPDATA\VodkaBuild\zen3.zip"
```

Extract each ZIP into its own writable installation directory **outside** the source tree. Install identical runtimes; use the same game executable, saves, settings, driver, and display mode. Back up saves first. Keep each installation's derived cache separate, warm both before measurement, and never commit game-derived data. The build script reuses the dist filename, so keep the copies.

## Baseline settings

Series S, 2560x1440 output, DLSS Quality preset K, full texture detail, hardware RT, Ray Reconstruction off, frame generation off, Reflex on, async compute on, 8 subrender workers, automatic memory budgets, full shader preparation, lazy pipelines off. Keep the same motion blur and other image settings across A/B. 60 FPS cap for uncensored performance measurements; use 30 FPS cap for the subsequent pacing acceptance run.

DLSS Quality is upscaled, not native 1440p rendering. Native here refers to real game frames rather than generated ones. DLAA/native-resolution rendering is a separate quality experiment.

## Measure

- Warm each build and use the same save, camera route, time of day and weather as closely as possible.
- Measure 120 seconds after 15 seconds of warmup, repeat in A/B/B/A order, including a dense city route and a heavy outdoor scene.
- Record F9 expanded overlay (real FPS, 1% and 0.1% low, longest frame, GPU busy, busiest thread, RAM, VRAM and DXGI budget). Save launcher logs; retain hitch lines and GPU timing information.
- Record GPU/CPU temperatures and GPU clocks if available. Compare like-for-like runs. Do not compare displayed generated FPS.
- Goal: sustainable 30 real FPS (33.33 ms per frame) with enough uncapped headroom, stable pacing at the 30 cap, 1% lows near 30, no new visual defects or crashes. Report exceptions rather than hiding slow runs.

## Next experiments — one change at a time

If GPU busy is near saturation, isolate RT and upscaler costs; preserve correct geometry and temporal history. If CPU prep or busiest thread is limiting, compare worker counts and profile before modifying scheduling. If DXGI budget is exhausted or shared usage rises, investigate streaming, retention and residency, using dynamic OS budget rather than fixed 12 GiB. If system RAM is tight, inspect pipeline retention and DirectStorage cache; do not disable safety checks.

Use the existing scripts/replay_stats.py and scripts/visual_compare.py for shader experiments when matching captures are available. Review reflections, shadows, water, glass, hair, foliage, disocclusion and moving objects manually; screenshot similarity alone cannot prove absence of temporal artifacts. Only accept changes with repeatable performance wins and no observed regressions. Keep main unchanged until tests and hardware runs pass.
