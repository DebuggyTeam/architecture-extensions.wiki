[![Under Construction](https://web.archive.org/web/20091026223346/http://geocities.com/phkerourio/_borders/ICONE_EN_CONSTRUCTION.GIF)](https://web.archive.org/web/20091026223346/http://geocities.com/phkerourio/_borders/ICONE_EN_CONSTRUCTION.GIF)
# With Gradle
Tablesaw uses the Modrinth Maven, so if you are not sure on how to use the maven, [read here](https://docs.modrinth.com/docs/tutorials/maven/).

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
      ctx.makeArchExBlocks(BlockType.ARCH, ExampleModBlockGroups.stone);
    }

    @Override
    public void itemGroups(Consumer<ItemGroup> itemGroupConsumer) {
        itemGroupConsumer.accept(ArchitectureExtensions.ITEM_GROUP);
    }
}
```

If your mod has a lot of blockgroups, you can do the following:
`ExampleModBlockGroups`
```java
public final class ExampleModBlockGroups {
    public static final BlockGroup stone = BlockGroup.of(
        new BlockGroup.GroupedBlock("stone", Blocks.STONE, (type, textureId) -> "examplemod:block/malachite", RecipeConfigurator.STONECUTTER, MapColor.LIME_GREEN)
    )
}
```