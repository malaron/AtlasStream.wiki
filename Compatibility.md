# Compatibility

## Tested

| Component | Version |
|---|---|
| Minecraft | 26.3 |
| Fabric Loader | 0.20.1 |
| Sodium | 0.9.2 |
| Iris | 1.11.7 |
| Shader packs | Kappa, Photon |
| Resource packs | 512x and 1024x packs |

Other combinations may work but have not been verified.

## Other mods

| Mod | Status |
|---|---|
| Sodium | Required for streaming and oversized atlases |
| Iris | Supported; PBR maps are left at their original resolution |
| Mod Menu / Yet Another Config Lib | Optional, for the settings screen |
| Better Block Entities (BBE) | Works, but see the chest and shulker flicker in [[Troubleshooting]] |

## GPUs

- **NVIDIA:** VRAM is detected automatically and the near-atlas budget adapts to it.
- **AMD / Intel:** VRAM cannot be detected, so set the budget yourself. See [[Configuration]].
- Sparse near atlases need `GL_ARB_sparse_texture`. Without it, Iris terrain falls back to the reduced atlas.
