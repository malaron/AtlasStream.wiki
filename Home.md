# AtlasStream

AtlasStream is a client-side Fabric mod that reduces the VRAM used by very large block-texture atlases (for example 512x and 1024x resource packs). Distant terrain uses a smaller low-resolution atlas, nearby terrain keeps full resolution, and only the high-resolution tiles that are currently needed are streamed in.

It works with Sodium and Iris, and normal/specular (LabPBR) textures are kept at their original resolution.

> **Status:** beta. Tested mainly on Minecraft 26.3. Anything not listed on [[Compatibility]] should be treated as experimental.

## Pages

- [[Installation]]: requirements and first-time setup
- [[Compatibility]]: tested versions and other mods
- [[Configuration]]: settings and the VRAM budget
- [[Troubleshooting]]: known issues and workarounds

## Links

- [Releases](https://github.com/malaron/AtlasStream/releases)
- [Source and full README](https://github.com/malaron/AtlasStream)
- [Report an issue](https://github.com/malaron/AtlasStream/issues)
