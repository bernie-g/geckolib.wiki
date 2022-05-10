# Shadowing should only be done if you really need it. Not only does it prevent GeckoLib from getting downloads on CurseForge for your mod (and subsequently prevents income from your mod), it also can be tricky to setup. Please only do this if you have a legitimate reason. If you do decide to shadow, consider donating to our [patreon!](https://www.patreon.com/geckosmods)
    
# Shadowing

In order to shadow GeckoLib, simply follow the [shadow's plugin documentation](https://imperceptiblethoughts.com/shadow/introduction/). Make sure to relocate Geckolib to it's own package.

You can view an example `build.gradle` that shadows Geckolib [here](https://gist.github.com/AzureDoom/3f0df105ac480c058a486879ebc86520). Credit to [Tslat](https://www.curseforge.com/members/scimiguy/projects) for the example!

### Initializing GeckoLib

**Important!**
If shadowing, you'll have to do a tiny bit more work to get it started.
    

If you are using Forge, simply put this line in your mod's constructor:

```java   
GeckoLib.initialize();
```

**Fabric:**

For Fabric, you'll have to do this in your mod's main `onInitialize()` method.

### Initializing ISyncable in Items

When you go to make your Item syncable via the ISyncable system, make sure to use your own Packet in place of these two calls to GeckoLibNetwork.

[Call 1](https://github.com/bernie-g/geckolib/blob/62137dd37927a3cfe6264499e9c0449afe8ed21f/src/main/java/software/bernie/example/item/PistolItem.java#L43)

[Call 2](https://github.com/bernie-g/geckolib/blob/62137dd37927a3cfe6264499e9c0449afe8ed21f/src/main/java/software/bernie/example/item/PistolItem.java#L69)
