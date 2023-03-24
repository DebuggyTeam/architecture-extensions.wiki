[![Under Construction](https://web.archive.org/web/20091026223346/http://geocities.com/phkerourio/_borders/ICONE_EN_CONSTRUCTION.GIF)](https://web.archive.org/web/20091026223346/http://geocities.com/phkerourio/_borders/ICONE_EN_CONSTRUCTION.GIF)
# With Gradle
Tablesaw uses the Modrinth Maven, so if you are not sure on how to use the maven, [read here](https://docs.modrinth.com/docs/tutorials/maven/).

In `build.gradle` add:
```
dependencies {
    // Your other dependencies for your project

    modImplementation "maven.modrinth:tablesaw:<versionID>"
}
```
Note: You can get [version IDs here](https://modrinth.com/mod/arch-ex/versions).

In `quilt.mod.json`, add
```json
"entrypoints": {
    "init": "com.example.<modID>.ExampleMod",
    //arch-ex entrypoint?
}
```

In `src/main/java/com/example/<modID>/`, add a java file named `ExampleModBlockGroups`and populate it with the following:
```java
public final class ExampleModBlockGroups {
    public static final BlockGroup SOMETHING = BlockGroup.of(
        //example mod blocks
    );
}
```