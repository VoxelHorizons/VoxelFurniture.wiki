# VoxelFurniture compatibility

| Minecraft server | Renderer | Distribution |
|---|---|---|
| 1.12.x–1.19.3 | Invisible armour-stand fallback | `VoxelFurniture-1.0.0-mc1.12-26.3.jar` |
| 1.19.4–26.3 | ItemDisplay and Interaction entity | Same universal VoxelFurniture JAR |

VoxelCore must use **its own matching server-version distribution**; consult the [VoxelCore compatibility table](https://github.com/VoxelHorizons/VoxelCore/wiki/Compatibility). Paper is auto-detected; supported Bukkit-compatible servers can use the fallback capability provider. **Folia is unsupported.**

The artifact name states the intended version envelope, not an assertion that every intermediate version and every optional integration was individually certified. In particular, modern display hitbox features do not apply to the legacy renderer.

For Bedrock, verify the exact Geyser/Floodgate configuration, generated pack and VoxelCore extension in use. Models, model swaps, seating and storage can differ between Java and Bedrock; do not assume unconditional parity.
