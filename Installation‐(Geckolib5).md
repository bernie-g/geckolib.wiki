GeckoLib is lightweight and easy to install - requiring only a few things to insert into your build.gradle file.

# Templates

<details>
<summary>1.21.5+</summary>

Add the following repository to your `build.gradle` file

```groovy
// This is the repositories block in your build.gradle. NOT the one in publishing, or in buildscript. If it does not exist already, create it.
repositories {
    exclusiveContent {
        forRepository {
            maven {
                name = 'GeckoLib'
                url = 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/'
            }
        }
        filter { 
            includeGroup('software.bernie.geckolib')
        }
    }
}
```

Then add GeckoLib to your dependencies in your `build.gradle`

<details>
<summary>Fabric</summary>

```groovy
dependencies {
    modImplementation "software.bernie.geckolib:geckolib-fabric-${minecraft_version}:${geckolib_version}"
}
```
</details>
<details>
<summary>Forge</summary>

```groovy
dependencies {
    implementation fg.deobf("software.bernie.geckolib:geckolib-forge-${minecraft_version}:${geckolib_version}")
}
```

Then add the mixins plugin to your project's pluginManagement repositories section in your `settings.gradle` file

```groovy
pluginManagement {
    repositories {
        maven { url = 'https://repo.spongepowered.org/repository/maven-public/' }
    }
}
```

And apply the mixins plugin in your `build.gradle` file

```groovy
plugins {
    id 'org.spongepowered.mixin' version '0.7.+'
}
```

</details>
<details>
<summary>NeoForge</summary>

```groovy
dependencies {
    implementation "software.bernie.geckolib:geckolib-neoforge-${minecraft_version}:${geckolib_version}"
}
```
</details>

Don't forget to add the `geckolib_version` property to your gradle.properties:

```properties
geckolib_version=??? Replace this with the current latest version of GeckoLib from Curseforge for your Minecraft version
```

Then refresh gradle and you should be good to go!

</details>

## Multiloader
GeckoLib is a multiloader project. Use the `common` package on the maven repository for your common module as necessary

100% of GeckoLib's functionality is in common, so there are no limitations on platform-specific functionality.

## Installing the Blockbench Plugin
If you have not yet installed the Blockbench plugin for Geckolib, follow the steps outlined [here](https://github.com/bernie-g/geckolib/wiki/Making-Your-Models-(Blockbench)#installing-the-plugin)