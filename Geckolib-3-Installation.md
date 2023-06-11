# Installing the Library
To install the actual geckolib library, insert this dependency snippet into your build.gradle. 

## For Quilt use:

**Quilt 1.18**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-quilt-1.18:3.0.45'
}
```

**Quilt 1.19.2**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-quilt-1.19:3.1.41'
}
```

## For Fabric use:

**Fabric 1.16.5 UNSUPPORTED**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-fabric-1.16.5:3.0.107:dev'
}
```

**Fabric 1.17 UNSUPPORTED**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-fabric-1.17:3.0.32'
}
```

**Fabric 1.18**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-fabric-1.18:3.0.80'
}
```

**Fabric 1.19.2**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-fabric-1.19:3.1.40'
}
```

## For Forge use:
    
**Forge 1.12.2 UNSUPPORTED**

```gradle
repositories{
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies{
        implementation fg.deobf('software.bernie.geckolib:geckolib-forge-1.12.2:3.0.31')
}
```
Example: https://github.com/TeamChocoQuest/ChocolateQuestRepoured/blob/1.12.2/build.gradle

**Forge 1.15.2 UNSUPPORTED**

```gradle
repositories{
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies{
        compile fg.deobf('software.bernie.geckolib:geckolib-forge-1.15.2:3.0.46')
}
```
Example: https://github.com/RealYusufIsmail/Ben-10-Mod/blob/1.15.x/build.gradle

**Forge 1.16.5 UNSUPPORTED**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        implementation fg.deobf('software.bernie.geckolib:geckolib-forge-1.16.5:3.0.106')
}
```

**Forge 1.17.1 UNSUPPORTED**

```gradle
repositories{
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies{
        implementation fg.deobf('software.bernie.geckolib:geckolib-1.17.1-forge:3.0.15')
}
```

**Forge 1.18**

```gradle
repositories{
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies{
        implementation fg.deobf('software.bernie.geckolib:geckolib-forge-1.18:3.0.57')
}
```

**Forge 1.19.2**

```gradle
repositories{
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies{
        implementation fg.deobf('software.bernie.geckolib:geckolib-forge-1.19:3.1.40')
}
```

## Multiloader:
GeckoLib does not explicitly support a multiloader setup, as it does not have a common sources to publish.
To use GeckoLib in a multiloader environment, simply add GeckoLib's Forge or Fabric sources as your dependency in common

An example of this can be found [here](https://github.com/Witixin1512/GeckoLib-MultiLoader-Template/tree/gl3-vanillagradle)

## Installing the BB Plugin
1. To install the plugin, start Blockbench and open the file File menu in the top left corner.
2. Select Plugins... to open the built-in plugin browser.
3. Make sure you are in the Available tab, then search for the plugin. Ex: `GeckoLib Animation Utils`
4. Once you have found it, press the Install button on the right-hand side.
