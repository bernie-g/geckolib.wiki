# Installing the Library
To install the actual Geckolib library, insert this dependency snippet into your build.gradle. 

## For Fabric use:

**Fabric 1.19.3**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-fabric-1.19.3:4.0.3'
}
```
Example: [Fabric](https://github.com/AzureDoom/MCDoom/blob/fabric1.19/build.gradle#L28-L42)

## For Quilt use:

**Quilt 1.19.3**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-quilt-1.19.3:4.0.3'
}
```
Example: TBD

## For Forge use:

**Forge 1.19.3**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation fg.deobf('software.bernie.geckolib:geckolib-forge-1.19.3:4.0.3')
}
```
Example: [Forge](https://github.com/AzureDoom/MCDoom/blob/forge1.19/build.gradle#L78-L90)

**FAILURE**

Do not put this in your build script section!

## Installing the BB Plugin
1. To install the plugin, start Blockbench and open the file File menu in the top left corner.
2. Select Plugins... to open the built-in plugin browser.
3. Make sure you are in the Available tab, then search for the plugin. Ex: `GeckoLib Animation Utils`
4. Once you have found it, press the Install button on the right-hand side.