# Installing Geckolib with a Architectury Project

## For Common use:
```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-fabric-1.16.5:3.0.51:dev'
}
```

## For Forge use:
```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        implementation fg.deobf('software.bernie.geckolib:geckolib-forge-1.16.5:3.0.49')
}
```

## For Fabric use:
```gradle
repositories {
        maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
}
dependencies {
        modImplementation 'software.bernie.geckolib:geckolib-fabric-1.16.5:3.0.51:dev'
}
```

### FULL EXAMPLES COMING SOON 