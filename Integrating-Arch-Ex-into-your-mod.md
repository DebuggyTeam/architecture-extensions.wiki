[![Under Construction](https://web.archive.org/web/20091026223346/http://geocities.com/phkerourio/_borders/ICONE_EN_CONSTRUCTION.GIF)](https://web.archive.org/web/20091026223346/http://geocities.com/phkerourio/_borders/ICONE_EN_CONSTRUCTION.GIF)

If you are running into problems with integrating Arch-Ex into your mod, join the [Debuggy](https://debuggy.gay/discord) discord for help.
# With JSON
If you rather use JSON to integrate with Architecture Extensions, refer to the documentation below:

For this to work, your json file(s) must be in either `src/main/resources/staticdata/architecture_extensions/example.json` or `minecraft/staticdata/architecture_extensions/example.json`
```json
{
  "only_if_present": "yeef_pineapple",
  "name": "yeefpineapple_block"
  "base_block": "yeef_pineapple:yeef_block",
  "textures": "yeef_pineapple:block/yeef_block",
  "recipes": "sawing",
  "map_color": "fire",
  "types_to_generate": [
    "arch", "beam"
  ]
}
```

`only_if_present`: Arch-Ex only generates the blocks specified in this file if this mod is present. Can be omitted or set to `null` to load the JSON regardless if the specified mod is present or not.

`name`: This field is optional but it can be used to override a block's name.

`base_block`: The block(s) to use from your mod to generate Arch-Ex blocks with.

`textures`: The textures to use.
  - If your block is a log, use `wood_with_log`; `wood_with_stem` functions fairly similarly in the case of warped crimson.
  - If your block has top, side and bottom textures; use `top_bottom`.
  - If your block has top and side textures; use `top`.
  - If your block only uses one texture for all sides; do `"all"`.
  - If need be, you can fall back to using `"yeef_pineapple:block/yeef_block"`.

`recipes`: The type of recipe to generate.
 - `stonecutting` makes a stonecutter recipe
 - `sawing` makes a [tablesaw](https://github.com/DebuggyTeam/tablesaw) recipe
 - `crafting` makes a crafting table recipe only for specific block types.
   Note: Can generate one or more crafting recipes.
 - `fence_to_post` makes a crafting table recipe for converting fences to fence posts
 - `post_to_fence` makes a crafting table recipe for converting fence posts back to fences
 - `wall_to_post` makes a crafting table recipe for converting walls to wall posts
 - `post_to_wall` makes a crafting table recipe for converting wall posts back to walls

`map_color`: What color will this block be on a map. Refer to [here](https://github.com/DebuggyTeam/architecture-extensions/blob/1.20/src/main/java/io/github/debuggyteam/architecture_extensions/util/MapColors.java#L10) for the full list of map colors.

`types_to_generate`: Arch-Ex will generate the blocktypes specified here. Refer to the [block list](https://github.com/DebuggyTeam/architecture-extensions/wiki/Integrating-Arch-Ex-into-your-mod#block-list) for available types.

# With Gradle
Architecture Extensions uses the Modrinth Maven, so if you are not sure on how to use the maven, [read here](https://docs.modrinth.com/docs/tutorials/maven/).

In `build.gradle` add:
```
dependencies {
    // Your other dependencies for your project

    modImplementation "maven.modrinth:arch-ex:<versionID>"
}
```
Note: You can get [version IDs here](https://modrinth.com/mod/arch-ex/versions).

In `quilt.mod.json`, add
```json
"entrypoints": {
    "init": "com.example.<modID>.ExampleMod",
    "architecture_extensions": "com.example.<modID>.ExampleModIntegration"
}

```
In `src/main/java/com/example/<modID>/`, add a java file named `ExampleModIntegration` and populate it with the following:
```java
public final class ExampleModIntegration implements ArchExIntegration {
    @Override
    public void integrate(Context ctx) {
      BlockGroup stone = BlockGroup.of(
        new BlockGroup.groupedBlock(...)
      );
      //ctx.makeArchExBlocks(BlockType type, BlockGroup... groups);
      ctx.makeArchExBlocks(BlockType.ARCH, stone);
    }

    @Override
    public void onBlockCreated(BlockGroup group, BlockType blockType, Block baseBlock, Block block) {
        ItemGroupUtil.pull(ArchitectureExtensions.ITEM_GROUP, blockType, baseBlock, block.asItem());
    }
}
```

If your mod has a lot of blockgroups, you can do the following:
`ExampleModBlockGroups`
```java
public final class ExampleModBlockGroups {
    public static final BlockGroup STONE = BlockGroup.of(
        new BlockGroup.GroupedBlock("stone", Blocks.STONE, (type, textureId) -> "examplemod:block/malachite", RecipeConfigurator.STONECUTTER, MapColor.LIME_GREEN)
    )
}
```

# Block List
A list of every Arch-Ex blocktype.

## Stone/Processed Stone
```
arch
octagonal_column
round_arch
roof
wall_column
wall_post
```
## Wood
```
beam
crown_molding
fence_post
joist
lattice
round_fence_post
transom
post_cap
post_lantern
```
## Metal
```
h_beam
i_beam
tube_metal
```
## Anything
```
facade
```

## This one very specific blocktype
```
rod; its just for the copper, bamboo and continuous end rods
```

# Lang file stuff
If you're looking to translate arch-ex: Go [here](https://github.com/DebuggyTeam/architecture-extensions/blob/1.20/src/main/resources/assets/architecture_extensions/lang/en_us.json).

To give your mod's arch-ex blocks a proper name, you should put `"architecture_extensions.grouped_block.<your_mod_block": "Your Mod Block"` in your mod's lang file.