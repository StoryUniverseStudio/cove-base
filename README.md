# Cove base

One adjustable rubber wall base for Blender, that covers the joint between a wall and the floor.

![A black strip and a grey strip of cove base](images/preview.jpg)

- **Curved foot:** or set Toe to 0 for a straight strip
- **Old glue:** the top can come away from the wall in places
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Cove base.blend`, or append the **Cove base** object to your scene. Select it and change the settings in its **Cove base** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Rubber** goes with the soft plastics in [Plastic](https://github.com/StoryUniverseStudio/plastic).

It runs along X. The origin is on the floor, against the wall, at the left end. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Length | The length |
| Height | The height |
| Thickness | The thickness |
| Toe | How far the foot curves out over the floor. 0 makes a straight strip |
| Loose | Places where the glue has let go |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Rubber | The material |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "cove-base-1220:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Cove base 1220 | 1.22 m × 15 mm × 101 mm | 4 ft long, with a curved foot |
| Straight base 1220 | 1.22 m × 3 mm × 101 mm | 4 ft long, with no foot |

Sizes are X × Y × Z.

Names, sizes and origins match at every level, so you can swap one level for another.

## Where the design comes from

It's 4 inches high, as in one university's [standards](https://pdc.arizona.edu/sites/default/files/2025-05/Section-09650-Resilient-Flooring-04.17.pdf). The rest is an estimate. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Plastic](https://github.com/StoryUniverseStudio/plastic).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.0:** finished files are no longer stored here. Their settings are under `presets` in `asset.json`, and [Asset format](https://github.com/StoryUniverseStudio/asset-format) makes them. The script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The adjustable file is the same
- **1.0.0:** first version
