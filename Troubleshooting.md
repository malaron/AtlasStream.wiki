# Troubleshooting

## Game crashes on startup with a Mixin error

If the log says a mixin such as `AbstractTextureAccessor` "was not found", the wrong JAR is installed. The `-sources` JAR is not a mod. Delete it and keep only `atlasstream-<version>-mc26.3.jar`. The error often appears under another mod's name (for example C2ME), which can be misleading.

## Chest and shulker box seams flicker (Better Block Entities)

**Affects:** closed chests, ender chests and shulker boxes, when BBE's chest or shulker optimization is on.

**Workaround:** in `config/BBEConfig.json`, set `optimize.chest` and `optimize.shulker` to `false`, then restart. The flicker stops.

Status: known issue, under investigation.

## Textures look blurry up close

- Run `/atlasstream near-debug` to see whether nearby sprites are resident.
- Check that `highResolutionCacheMiB` suits your GPU (see [[Configuration]]). On AMD and Intel the budget is not auto-detected.
- Use `/atlasstream vram` to see how much memory is in use.

## Textures wrong after switching resource packs or F3 + T

Fixed in 1.0.0-beta.2. Update if you see shulker boxes with wrong bottoms or missing textures after a reload.

## Slow first load

The first build for a large pack takes a while. Results are cached under `cache/atlasstream`, so later launches are much faster. Changing packs or mods rebuilds the affected parts.

## Reporting a bug

Open an [issue](https://github.com/malaron/AtlasStream/issues) with:

- AtlasStream, Minecraft, Sodium and Iris versions
- Your resource pack (and size) and shader pack
- Your GPU
- `logs/latest.log`
- Whether the problem happens with a vanilla pack, and with AtlasStream disabled
