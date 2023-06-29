GeckoLib is lightweight and easy to install - requiring only a standard dependency insert into your build.gradle file.

# Templates

<details>
<summary>1.18</summary>

<details>
<summary>Quilt</summary>

```gradle
// This is the repositories block in your build.gradle. NOT the one in publishing, or in buildscript. If it does not exist already, create it.
repositories {
    maven {
        name = 'GeckoLib'
        url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' 
    }
}

dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-quilt-1.18:3.0.46'
}
```

</details>
<details>
<summary>Fabric</summary>

```gradle
// This is the repositories block in your build.gradle. NOT the one in publishing, or in buildscript. If it does not exist already, create it.
repositories {
    maven {
        name = 'GeckoLib'
        url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' 
    }
}

dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-fabric-1.18:3.0.80'
}
```

</details>
<details>
<summary>Forge</summary>

```gradle
// This is the repositories block in your build.gradle. NOT the one in publishing, or in buildscript. If it does not exist already, create it.
repositories {
    maven {
        name = 'GeckoLib'
        url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' 
    }
}

dependencies {
        implementation fg.deobf('software.bernie.geckolib:geckolib-forge-1.18:3.0.57')
}
```

</details>

</details>
<details>
<summary>1.19</summary>

<details>
<summary>Quilt</summary>

```gradle
// This is the repositories block in your build.gradle. NOT the one in publishing, or in buildscript. If it does not exist already, create it.
repositories {
    maven {
        name = 'GeckoLib'
        url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' 
    }
}

dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-quilt-1.19:3.1.41'
}
```

</details>
<details>
<summary>Fabric</summary>

```gradle
// This is the repositories block in your build.gradle. NOT the one in publishing, or in buildscript. If it does not exist already, create it.
repositories {
    maven {
        name = 'GeckoLib'
        url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' 
    }
}

dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-fabric-1.19:3.1.40'
}
```

</details>
<details>
<summary>Forge</summary>

```gradle
// This is the repositories block in your build.gradle. NOT the one in publishing, or in buildscript. If it does not exist already, create it.
repositories {
    maven {
        name = 'GeckoLib'
        url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' 
    }
}

dependencies {
        implementation fg.deobf('software.bernie.geckolib:geckolib-forge-1.19:3.1.40')
}
```

</details>

</details>

## Other Versions
GeckoLib is also available on numerous versions other than the above templated options.
To utilise these, simply follow the usual mod dependency instructions for your given modloader, using the latest GeckoLib version for the Minecraft version.

The dependency block below can be used in all cases irrespective of version:
```gradle
// This is the repositories block in your build.gradle. NOT the one in publishing, or in buildscript. If it does not exist already, create it.
repositories {
    maven {
        name = 'GeckoLib'
        url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' 
    }
}
```


## Multiloader:
GeckoLib does not explicitly support a multiloader setup, as it does not have a common sources to publish.
To use GeckoLib in a multiloader environment, simply add GeckoLib's Forge or Fabric sources as your dependency in common

An example of this can be found [here](https://github.com/Witixin1512/GeckoLib-MultiLoader-Template/tree/gl3-vanillagradle)

## Installing the Blockbench Plugin
If you have not yet installed the Blockbench plugin for Geckolib, follow the steps outlined [here](https://github.com/bernie-g/geckolib/wiki/Making-Your-Models-(Blockbench)#installing-the-plugin)
