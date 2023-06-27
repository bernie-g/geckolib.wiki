# Installing the Library
To install the GeckoLib library in your development environment, you will need to add a couple things to your build files

## Forge:
Add the following to your `build.gradle` file

**NOTE:** This does **not** go in the buildscript section of your `build.gradle`!
```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        implementation fg.deobf("software.bernie.geckolib:geckolib-forge-${minecraft_version}:${geckolib_version}")
}
```

Ensuring that you have the relevant properties in your `gradle.properties` file:

```properties
minecraft_version=1.20
geckolib_version=4.2
```

Then add the mixins plugin to your project's buildscript repositories (either in the top of your `build.gradle`, or in `settings.gradle` file)

```gradle
buildscript {
        repositories {
                maven { url = 'https://repo.spongepowered.org/repository/maven-public/' }
        }
}
```

And apply the mixins plugin in your `build.gradle` file

```gradle
plugins {
        id 'org.spongepowered.mixin' version '0.7.+'
}
```
Then refresh your gradle project, and regenerate your run configs

For more information on setting up mixins, see [here](https://darkhax.net/2020/07/mixins)

## Fabric/Quilt:
Add the following to your `build.gradle` file, then refresh gradle for your project

**NOTE:** This does not go in the buildscript section of your build.gradle!
```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation "software.bernie.geckolib:geckolib-fabric-${minecraft_version}:${geckolib_version}"
}
```

## Multiloader:
GeckoLib does not explicitly support a multiloader setup yet, as it does not have a common sources to publish.
To use GeckoLib in a multiloader environment, simply add GeckoLib's Forge or Fabric sources as your dependency in common

An example of this can be found [here](https://github.com/Witixin1512/GeckoLib-MultiLoader-Template/tree/gl4-vanillagradle)

## Installing the Blockbench plugin
1. To install the plugin, start Blockbench and open the file File menu in the top left corner.
2. Select Plugins... to open the built-in plugin browser.
3. Make sure you are in the Available tab, then search for the plugin. Ex: `GeckoLib Animation Utils`
4. Once you have found it, press the Install button on the right-hand side.