# Installing the Library
To install the actual geckolib library, insert this dependency snippet into your build.gradle. 

## For Fabric use:

**Fabric 1.16.5**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-fabric-1.16.5:3.0.60:dev'
}
```

**Fabric 1.17**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-fabric-1.17:3.0.31'
}
```

**Fabric 1.18**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-fabric-1.18:3.0.24'
}
```

## For Forge use:
    
**Forge 1.12.2**

```gradle
repositories{
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies{
        implementation fg.deobf('software.bernie.geckolib:forge-1.12.2-geckolib:3.0.14')
}
```

**Forge 1.15.2**

```gradle
repositories{
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies{
        compile fg.deobf('software.bernie.geckolib:geckolib-forge-1.15.2:3.0.46')
}
```

**Forge 1.16.5**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        implementation fg.deobf('software.bernie.geckolib:geckolib-forge-1.16.5:3.0.58')
}
```

**Forge 1.17.1**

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
        implementation fg.deobf('software.bernie.geckolib:geckolib-1.18-forge:3.0.4')
}
```

**FAILURE**

Do not put this in your buildscript section!
    
### Initializing GeckoLib

**Important!**
Since GeckoLib is no longer an actual mod but rather a plain old library, you'll have to do a tiny bit more work to get it started.
    

If you are using forge, simply put this line in your mod's constructor:

```java   
GeckoLib.initialize();
```

**Fabric:**

For Fabric, you'll have to do this in your mod's `onInitialize()` method.

## Installing the BB Plugin
To install the blockbench plugin, simply go to `File` -> `Plugins` -> `Available` -> `Install GeckoLib Animation Utils`.
