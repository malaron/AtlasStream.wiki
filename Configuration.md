# Configuration

Settings are in `config/atlasstream.properties`, or in game through Mod Menu when Yet Another Config Lib is installed.

| Setting | Default | Meaning |
|---|---:|---|
| `highResolutionDistance` | 128 blocks | Distance within which nearby textures use full resolution. `0` disables near textures. |
| `hysteresis` | 16 blocks | Dead band that prevents flicker when switching between near and far detail. |
| `highResolutionCacheMiB` | 1024 | Tile cache limit without Iris; soft near-atlas budget with Iris. Range 64-16384. |
| `diskCacheMiB` | 6144 | Disk budget for cached atlases and tiles. `0` disables new cache writes. |
| `targetResolution` | 64 | Largest sprite size in the low atlas: 16, 32, 64, 128 or 256. Smaller sprites are never upscaled. |
| `debugTintLowResolution` | false | Tints low-resolution terrain magenta so you can see where it is used. |
| `enableOnLaunch` | true | Builds and activates streamed mode automatically. Needs a restart. |

Reload resource packs (**F3 + T**) after changing the target resolution.

## VRAM budget

With Iris, the near atlas is capped at 25% of your GPU's memory, or `highResolutionCacheMiB` if that is smaller.

- **NVIDIA:** memory is detected automatically.
- **AMD / Intel:** memory cannot be detected, so the cap is only `highResolutionCacheMiB`. Lower it on a small card (for example 8 GB) and raise it on a large one.

Advanced JVM arguments:

| Argument | Meaning |
|---|---|
| `-Datlasstream.vramMiB=8192` | Override the detected GPU memory, in MiB. |
| `-Datlasstream.vramBudgetFraction=0.25` | Share of GPU memory used for the near-atlas cap. |

## Chat commands

| Command | What it does |
|---|---|
| `/atlasstream preview-distance` | Turns on distance-based detail |
| `/atlasstream preview-low` | Shows the reduced atlas for testing |
| `/atlasstream config` | Prints or changes saved settings |
| `/atlasstream vram` | Reports VRAM use |
| `/atlasstream cache` | Reports cache and budget information |
| `/atlasstream near-debug` | Reports near-atlas detail, useful for missing sharpness |
