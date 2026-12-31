# Cove base: notes for AI agents

One adjustable rubber wall base for Blender, that covers the joint between a wall and the floor. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Cove base.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Cove base.blend", link=False) as (src, dst):
    dst.objects = ["Cove base"]
base = dst.objects[0]
bpy.context.scene.collection.objects.link(base)

modifier = base.modifiers["Cove base"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Length"]).value = 3.0
base.update_tag()
```

## What to rely on

- **Origin:** the left end, on the floor, against the wall. It stands out towards -Y.
- **Material slots:** `Rubber`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **Corners aren't mitred.** Let two strips meet, and their feet overlap a little.

## Change it

The script is `cove-base/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render the foot from the side, at all three detail levels.
