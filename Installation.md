# Installing VoxelFurniture

1. Use a supported Bukkit/Paper-compatible Minecraft server. **Folia is not supported.**
2. Download **exactly one** matching [VoxelCore v1.0.0 server-version JAR](https://github.com/VoxelHorizons/VoxelCore/releases/tag/v1.0.0).
3. Download [`VoxelFurniture-1.0.0-mc1.12-26.3.jar`](https://github.com/VoxelHorizons/VoxelFurniture/releases/tag/v1.0.0) from the official release.
4. Stop the server; install both JARs in `plugins/`; restart. Do not mix incompatible or snapshot Core and Furniture versions.
5. Check that VoxelCore content loads before adding furniture definitions. Furniture items and models are declared through VoxelCore's content pack system.
6. Add furniture definitions under your VoxelCore pack, then validate the pack, build the Java resource pack and reload as appropriate. See [Furniture Definitions](Furniture-Definitions) and the [VoxelCore Wiki](https://github.com/VoxelHorizons/VoxelCore/wiki).
7. Test placement, use, removal and persistence in a safe test world before deploying to production.

## Bedrock

For Bedrock players, review the VoxelCore [Bedrock and Geyser](https://github.com/VoxelHorizons/VoxelCore/wiki/Bedrock-and-Geyser) guide. The Geyser extension and Bedrock assets require separate configuration. Bedrock rendering and interaction parity must be verified on the actual client/build combination.

## Safety

Back up `plugins/VoxelFurniture/` and the applicable world data before changing definitions or updating. Follow [Upgrading and Backups](Upgrading-and-Backups) for rollback notes.
