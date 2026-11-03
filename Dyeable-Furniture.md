## Dyeable furniture (Minecraft 1.21.4+)

VoxelFurniture preserves VoxelCore's per-item dye colour when furniture is placed, re-rendered, animated, persisted,
broken, or picked in Creative. Right-click placed dyeable furniture with a vanilla dye to recolour it. Survival
consumes one dye; Creative does not. The player needs `voxelfurniture.dye`, granted by default.

The attached curtain-style setup can be declared once and recoloured without separate items or models per colour:

```yaml
items:
  curtain_open:
    material: PAPER
    display_name: "&fCurtain"
    render:
      model: voxel:furniture/curtain/curtain_open
      custom_model_data:
        color: '#FFFFFF'
      rule:
        model:
          id: voxel:furniture/curtain/curtain_open
          tint: color
    properties:
      dyeable:
        key: color
        color: '#FFFFFF'
      furniture:
        renderer: auto
        placement: ALL
        hitbox:
          width: 1.0
          height: 1.0
          offset:
            x: 0.0
            y: 0.0
            z: 0.0
        scale: 1.0
        rotation_step: 90
        offset:
          x: 0.0
          y: 0.0
          z: 0.0
        animation:
          use: voxel:curtain_closed
          sync_neighbors: true

  curtain_closed:
    extends: curtain_open
    abstract: true
    render:
      model: voxel:furniture/curtain/curtain_closed
      rule:
        model:
          id: voxel:furniture/curtain/curtain_closed
          tint: color
```

Every tinted face in both authored models must use `tintindex: 0`. The closed abstract definition inherits the same
stable colour key. Because this furniture has no inventory, right-clicking alternates between `curtain_open` and
`curtain_closed`; the current dye colour is preserved across every transition.

Animation and blockstate variants also use their resolved inherited **render-time furniture properties**. A child can
therefore override `renderer`, `hitbox`, `scale`, `view_distance`, or `offset` while inheriting unspecified values
from its parent. Keep these overrides below `properties.furniture`; placing `offset` directly below `properties`
creates an unrelated property that VoxelFurniture does not read.

For example, this closed curtain keeps the parent's X/Z/rotation but changes only its Y offset:

```yaml
  curtain_closed:
    extends: curtain_open
    abstract: true
    render:
      model: voxel:furniture/basic/curtain/curtain_closed
      rule:
        model:
          id: voxel:furniture/basic/curtain/curtain_closed
          tint: color
    properties:
      furniture:
        offset:
          y: -0.5
```

Collision blocks, placement rules, inventory state, drops, and the concrete furniture identity continue to belong to
the placed concrete definition; changing a visual variant cannot move or replace its managed collision cells.

```yaml
items:
  oak_table:
    material: OAK_PLANKS
    display_name: "&fOak Table"
    render:
      model: voxel:furniture/basic/oak_table
    properties:
      furniture:
        renderer: auto
        rotation_step: 90
        blockstates:
          - neighbors: [north, east, south, west]
            model_item: voxel:oak_table_middle
          - neighbors: [north, east, south]
            model_item: voxel:oak_table_middle
          - neighbors: [north, east]
            model_item: voxel:oak_table_corner
          - neighbors: [north, south]
            model_item: voxel:oak_table_middle
          - neighbors: [north]
            model_item: voxel:oak_table_end
            rotation: 0
  oak_table_end:
    extends: oak_table
    abstract: true
    render:
      model: voxel:furniture/basic/oak_table_side
  oak_table_corner:
    extends: oak_table
    abstract: true
    render:
      model: voxel:furniture/basic/oak_table_corner
  oak_table_middle:
    extends: oak_table
    abstract: true
    render:
      model: voxel:furniture/basic/oak_table_middle
```

Directions are world north/east/south/west. Rules are tried most-specific-first. For equally-specific
rules, an exact/unrotated pattern match is preferred over a rule that only matches after one or more quarter-turns;
remaining ties use YAML order. Each pattern rotates through 90-degree turns by default. Use `rotate: false` for
explicit inner/outer corner patterns that must represent only the directions written in YAML. `rotation` changes
the selected model yaw after a rule matches; it does not disable pattern rotation.
For directional furniture such as benches, set `relative: true` and `rotate: false` on each rule.
Directions then follow the furniture's snapped placement yaw (north at yaw 0). By default, relative rules count only
neighbors of the same concrete item ID **and facing**, preserving the original bench behavior.

Use `neighbor_facing` when a rule must distinguish the neighbour's orientation. Supported values are `SAME` (the default), `SAME_OR_CORNER`, `PERPENDICULAR`, `CLOCKWISE`, `COUNTERCLOCKWISE`, `OPPOSITE`, and `ANY`. `SAME_OR_CORNER` counts aligned neighbours plus a perpendicular neighbour only when that neighbour continues onto the other axis as a real L junction. This lets the straight arm beside a corner use its middle model without treating an unrelated sideways chair as connected. `PERPENDICULAR` selects only furniture turned 90 degrees relative to the current piece; use `CLOCKWISE` and `COUNTERCLOCKWISE` when mirrored connections need different model rotations.

Set `aligned_only: false` on a relative rule when differently facing pieces must still count as connected. This is
useful for modular seating: a straight chair next to a 90-degree corner can still become a middle segment, while
local L-shaped patterns can distinguish inner and outer corners. `aligned_only` defaults to `true`, so existing
content does not change.

The selected model retains its placement yaw; `rotation` can still add an offset for an authored model facing
differently. A left-end model with legs on its local west side therefore needs a neighbor on its local east side.
Rules without `relative: true` retain the original world-direction matching used by tables.
`absent: [direction, ...]` can prevent a rule matching extra neighbors. When no rule matches,
the base item's model and original placement yaw are retained. Only directly adjacent furniture
of the same concrete ID at the same height connects. State changes never alter collision cells.
Blockstates require `rotation_step: 90`. Collision blocks are optional and do not participate in neighbor detection.
