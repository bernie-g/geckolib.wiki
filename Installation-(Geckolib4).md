GeckoLib is lightweight and easy to install - requiring only a few things to insert into your build.gradle file.

# Templates
<details>
<summary>26.1+</summary>

See the new wiki: [https://wiki.geckolib.com/docs/geckolib5/quick-reference](https://wiki.geckolib.com/docs/geckolib5/quick-reference)
</details>
<details>
<summary>1.20.5+</summary>

Add the following repository to your `build.gradle` file

```groovy
// This is the repositories block in your build.gradle. NOT the one in publishing, or in buildscript. If it does not exist already, create it.
repositories {
	maven {
		name = 'GeckoLib'
		url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/'
		content {
			includeGroup("software.bernie.geckolib")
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
<details>
<summary>1.19.3->1.20.4</summary>

<details>
<summary>Fabric</summary>

Add the following to your `build.gradle` file, then refresh gradle for your project

```groovy
// This is the repositories block in your build.gradle. NOT the one in publishing, or in buildscript. If it does not exist already, create it.
maven {
        name = 'GeckoLib'
        url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/'
        content {
                includeGroupByRegex("software\\.bernie.*")
                includeGroup("com.eliotlash.mclib")
        }
}

dependencies {
        modImplementation("software.bernie.geckolib:geckolib-fabric-${minecraft_version}:${geckolib_version}")
        implementation("com.eliotlash.mclib:mclib:20")
}
```

Don't forget to add the `geckolib_version` property to your gradle.properties:

```properties
geckolib_version=??? Replace this with the current latest version of GeckoLib from Curseforge for your Minecraft version
```

</details>
<details>
<summary>Forge</summary>

Add the following to your `build.gradle` file

```groovy
// This is the repositories block in your build.gradle. NOT the one in publishing, or in buildscript. If it does not exist already, create it.
maven {
        name = 'GeckoLib'
        url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/'
        content {
                includeGroupByRegex("software\\.bernie.*")
                includeGroup("com.eliotlash.mclib")
        }
}

dependencies {
        implementation fg.deobf("software.bernie.geckolib:geckolib-forge-${minecraft_version}:${geckolib_version}")
        implementation("com.eliotlash.mclib:mclib:20")
}
```

Don't forget to add the `geckolib_version` property to your gradle.properties:

```properties
geckolib_version=??? Replace this with the current latest version of GeckoLib from Curseforge for your Minecraft version
```

Then add the mixins plugin to your project's buildscript repositories (either in the top of your `build.gradle`, or in `settings.gradle` file)

```groovy
buildscript {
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
Then refresh your gradle project, and regenerate your run configs

</details>

## Other Versions
GeckoLib is also available on numerous versions other than the above templated options.
To utilise these, simply follow the usual mod dependency instructions for your given modloader, using the latest GeckoLib version for the Minecraft version.

The dependency block below can be used in all cases irrespective of version:
```groovy
// This is the repositories block in your build.gradle. NOT the one in publishing, or in buildscript. If it does not exist already, create it.
maven {
        name = 'GeckoLib'
        url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/'
        content {
                includeGroupByRegex("software\\.bernie.*")
                includeGroup("com.eliotlash.mclib")
        }
}
```
</details>

## Multiloader:
### 1.20.5+
As of Minecraft 1.20.5, GeckoLib is fully multiloader compatible. You can utilise the common package as normal with the various platform packages available as is normal for multiloader projects.

100% of GeckoLib's functionality is in common, so there is no limitations on platform-specific functionality.

### 1.20.4 and below
For Minecraft 1.20.4 and below, GeckoLib does not explicitly support a multiloader setup, as it does not have a common sources to publish.
To use GeckoLib in a multiloader environment, simply add GeckoLib's Forge or Fabric sources as your dependency in common

You will likely need to do some platform-specific handling for things like items and armour.

## Installing the Blockbench Plugin
If you have not yet installed the Blockbench plugin for Geckolib, follow the steps outlined [here](https://github.com/bernie-g/geckolib/wiki/Making-Your-Models-(Blockbench)#installing-the-plugin)