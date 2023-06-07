# Installing the Library
To install the actual GeckoLib library, insert this dependency snippet into your build.gradle. 

NOTE: This does not go in the buildscript section of your build.gradle!

## For Fabric use:

**Fabric 1.19.4**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation "software.bernie.geckolib:geckolib-fabric-${minecraft_version}:${geckolib_version}"
}
```

## For Quilt use:

**Quilt 1.19.4**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation "software.bernie.geckolib:geckolib-quilt-${minecraft_version}:${geckolib_version}"
}
```

## For Forge use:

**Forge 1.19.4**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        implementation fg.deobf("software.bernie.geckolib:geckolib-forge-${minecraft_version}:${geckolib_version}")
}
```

## Installing the Blockbench plugin
1. To install the plugin, start Blockbench and open the file File menu in the top left corner.
2. Select Plugins... to open the built-in plugin browser.
3. Make sure you are in the Available tab, then search for the plugin. Ex: `GeckoLib Animation Utils`
4. Once you have found it, press the Install button on the right-hand side.