# Installing the Library
To install the actual GeckoLib library, insert this dependency snippet into your build.gradle. 

NOTE: This does not go in the buildscript section of your build.gradle!

## For Fabric/Quilt use:
```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation "software.bernie.geckolib:geckolib-fabric-${minecraft_version}:${geckolib_version}"
}
```

## For Forge use:
```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        implementation fg.deobf("software.bernie.geckolib:geckolib-forge-${minecraft_version}:${geckolib_version}")
}
```

Then add the mixins plugin to your project's buildscript repositories (either in the top of your build.gradle, or in settings.gradle file)

```gradle
buildscript {
        repositories {
                maven { url = 'https://repo.spongepowered.org/repository/maven-public/' }
        }
}
```

And apply the mixins plugin in your build.gradle file

```gradle
plugins {
        id 'org.spongepowered.mixin' version '0.7.+'
}
```
For more information on setting up mixins, see [here](https://darkhax.net/2020/07/mixins)

## Installing the Blockbench plugin
1. To install the plugin, start Blockbench and open the file File menu in the top left corner.
2. Select Plugins... to open the built-in plugin browser.
3. Make sure you are in the Available tab, then search for the plugin. Ex: `GeckoLib Animation Utils`
4. Once you have found it, press the Install button on the right-hand side.