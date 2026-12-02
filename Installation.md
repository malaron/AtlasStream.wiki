# Installation

## Requirements

- Minecraft 26.3
- Fabric Loader 0.20.1 or newer
- Fabric API
- Sodium (needed for distance-based streaming and oversized atlases)
- Optional: Iris, for shader packs. Full sparse near-atlas behavior also needs the `GL_ARB_sparse_texture` GPU extension.
- Optional: Mod Menu and Yet Another Config Lib, for the in-game settings screen

## Install

1. Download `atlasstream-<version>-mc26.3.jar` from the [releases page](https://github.com/malaron/AtlasStream/releases). Use only official releases.
2. Put the JAR in your `mods` folder with Fabric API and Sodium. Make sure **only that one AtlasStream JAR** is there. The `-sources` JAR is not a mod and will stop the game from launching.
3. Start the game and join a world.
4. Wait for the first atlas build to finish. Large packs can take a minute or more the first time; later launches use a disk cache and are much faster.

## After changing settings

Reload resource packs with **F3 + T** after changing anything that affects how the atlas is built, such as the target resolution.

## Updating

Remove the old AtlasStream JAR before adding the new one. Never keep two versions installed.
