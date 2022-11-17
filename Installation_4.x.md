# Installing the Library
To install the actual Geckolib library, insert this dependency snippet into your build.gradle. 

## For Fabric use:

**Fabric 1.19.3**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-TBD:TBD'
}
```
Example: TBD

## For Quilt use:

**Quilt 1.19.3**

```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-TBD:TBD'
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
        modImplementation fg.deobf('software.bernie.geckolib:geckolib-TBD:TBD')
}
```
Example: TBD