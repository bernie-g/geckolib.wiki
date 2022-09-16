# Examples
GeckoLib comes packaged with an examplemod. It is not built in the final jar, but you can run it and mess with it by cloning the geckolib repo and running it like a normal mod.

## Entities
GeckoLib has three example entities, a [Bat](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/entity/GeoExampleEntity.java) that uses molang for all it's animations, a [Bike](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/entity/BikeEntity.java) that showcases some more advanced molang queries and a [Layer Entity](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/entity/LEEntity.java) that showcases how to use GeoLayers with Geckolib models. 

### Baby Mobs
<a href="https://www.youtube.com/watch?v=OMuaxSKz-M8"><img src="http://img.youtube.com/vi/OMuaxSKz-M8/0.jpg" width="240"></a>
<a href="https://www.youtube.com/watch?v=dTdlpImqYAE"><img src="http://img.youtube.com/vi/dTdlpImqYAE/0.jpg" width="240"></a>

### Variant Mobs
<a href="https://www.youtube.com/watch?v=LqjpfAEzaOE"><img src="http://img.youtube.com/vi/LqjpfAEzaOE/0.jpg" width="240"></a>
<a href="https://www.youtube.com/watch?v=UZMvB_5Man0"><img src="http://img.youtube.com/vi/UZMvB_5Man0/0.jpg" width="240"></a>

### Basic Swing Attack Animations
<a href="https://www.youtube.com/watch?v=p5DHJHBevPM"><img src="http://img.youtube.com/vi/p5DHJHBevPM/0.jpg" width="240"></a>
<a href="https://www.youtube.com/watch?v=_Ob2XCsfboI"><img src="http://img.youtube.com/vi/_Ob2XCsfboI/0.jpg" width="240"></a>


## Blocks
GeckoLib has the [Botarium](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/block/tile/BotariumTileEntity.java) and [Fertilizer](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/block/tile/FertilizerTileEntity.java) example block models. The Botariumsimply opens up over and over again and the Fertilizerswitches models, textures, and animations based on the current rain state. 


## Items
The [`JackInTheBoxItem`](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/item/JackInTheBoxItem.java) is the most detailed and well-commented example so far. Make sure you take a look at it, it serves as a good example. The item plays music and an animation on right click.


## Armor
The [`PotatoArmorItem`](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/item/PotatoArmorItem.java) is the second most detailed example. It plays the armor animation only when all 4 armor pieces are put on.


## Replaced Entities
The only replaced entity example is the [`ReplacedCreeperEntity`](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/entity/ReplacedCreeperEntity.java), which is self-explanatory.

# Disabling the examples
The examples only appear in the development environment. They can be disabled though.

To disable them simply put the following line above `Geckolib.initialize()` in your mod's constructor:
```JAVA
GeckolibMod.DISABLE_IN_DEV = true;
```