# Updating, backing up and rolling back VoxelFurniture

Before updating VoxelCore, VoxelFurniture or content definitions, stop your server and back up `plugins/VoxelCore/`, `plugins/VoxelFurniture/`, the relevant worlds, plugin JARs and pack/model assets. In particular, `plugins/VoxelFurniture/furniture.yml` stores persistent furniture instances and inventory contents.

Update VoxelCore with the distribution matching the server version, then install the corresponding VoxelFurniture release. Restart and check logs; test placed furniture, inventories, model swaps, seats, chunk unload/reload, permissions and a second restart before allowing normal player access.

For rollback, restore the compatible *set* of previous JARs, plugin data, packs and world backup. Never assume a newer saved data format can safely be read by an older plugin. Do not downgrade over live data without a verified recovery copy.
