# Examples
GeckoLib comes with several example implementations of its various features.

In GeckoLib4.5, the examples were split out of the base library and into their own repositories. For more info, select the option below for your current version

<details>
<summary>GeckoLib4-4.4 (1.19.3->1.20.4)</summary>

## Note
GeckoLib's example implementations are only present while in development environments, and can be accessed during debug runs or through the IDE in the [example package](https://github.com/bernie-g/geckolib/tree/1.20.1/Forge/src/main/java/software/bernie/example)

## Disabling Geckolib Dev Mode Only Examples
If for some reason you don't want GeckoLib to have its built-in example items/blocks/entities/etc while in dev, add the below property to your run configuration in your `build.gradle` file

`property 'geckolib.disable_examples', 'true'`

## Entities
GeckoLib has 8 example entities: 
* A [Bat](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/example/entity/BatEntity.java) that uses molang for all its animations, as well as showcasing worldspace bone positioning and head turning
* A [Vehicle](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/example/entity/BikeEntity.java) that showcases some more advanced molang queries 
* An [Abstract Entity](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/example/entity/CoolKidEntity.java) that showcases how to use GeoLayers with Geckolib models
* The [Dynamic Entity](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/example/entity/DynamicExampleEntity.java) that showcases the extra features when using the [DynamicGeoEntityRenderer](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/geckolib/renderer/DynamicGeoEntityRenderer.java).
* A [Fake Glass Entity](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/example/entity/FakeGlassEntity.java) that uses the `DynamicGeoEntityRenderer` to show per-bone texture handling
* A [Parasite Entity](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/example/entity/ParasiteEntity.java) That shows multiple controllers working together for a basic walking & attacking creature
* A [Car Entity](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/example/entity/RaceCarEntity.java) That shows usage of animated textures
* A [Replaced Creeper Entity](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/example/entity/ReplacedCreeperEntity.java) That shows how to use the [GeoReplacedEntityRenderer](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/geckolib/renderer/GeoReplacedEntityRenderer.java) to replace existing non-geckolib entity models

## Blocks
GeckoLib has the [Gecko Habitat](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/example/block/entity/GeckoHabitatBlockEntity.java) and [Fertilizer](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/example/block/entity/FertilizerBlockEntity.java) example block models. The Habitat is a static single-animation block and the Fertilizer switches models, textures, and animations based on the current rain state. 

## Items
The [`JackInTheBoxItem`](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/example/item/JackInTheBoxItem.java) is an example animated item that plays music and an animation on right click.

## Armor
[`GeckoArmorItem`](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/example/item/GeckoArmorItem.java) and [`WolfArmorItem`](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/example/item/WolfArmorItem.java) are animated armor examples that plays an idle animation only when all 4 armor pieces are equipped.

## Replaced Entities
The [`ReplacedCreeperEntity`](https://github.com/bernie-g/geckolib/blob/1.20.1/Forge/src/main/java/software/bernie/example/entity/ReplacedCreeperEntity.java) is an example of a GeckoLib animated model dynamically replacing an existing vanilla entity model

</details>
<details>
<summary>GeckoLib4.5+ (1.20.5+)</summary>

## Note
In GeckoLib4.5+, the example implementations were split off into their [own repository](https://github.com/bernie-g/geckolib-examples) with a branch for each loader and one for multiloader.

These were designed to be barebones implementations, so that implementation details can be seen with minimal fluff.

## Entities
GeckoLib has 8 example entities: 
* A [Bat](https://github.com/bernie-g/geckolib-examples/tree/NeoForge-1.20.5/src/main/java/com/example/examplemod/entity/BatEntity.java) that uses molang for all its animations, as well as showcasing worldspace bone positioning and head turning
* A [Vehicle](https://github.com/bernie-g/geckolib-examples/tree/NeoForge-1.20.5/src/main/java/com/example/examplemod/example/entity/BikeEntity.java) that showcases some more advanced molang queries 
* An [Abstract Entity](https://github.com/bernie-g/geckolib-examples/tree/NeoForge-1.20.5/src/main/java/com/example/examplemod/entity/CoolKidEntity.java) that showcases how to use GeoLayers with Geckolib models
* The [Dynamic Entity](https://github.com/bernie-g/geckolib-examples/tree/NeoForge-1.20.5/src/main/java/com/example/examplemod/entity/DynamicExampleEntity.java) that showcases the extra features when using the [DynamicGeoEntityRenderer](https://github.com/bernie-g/geckolib/blob/multiloader-but-for-real-this-time/common/src/main/java/software/bernie/geckolib/renderer/specialty/DynamicGeoEntityRenderer.java).
* A [Fake Glass Entity](https://github.com/bernie-g/geckolib-examples/tree/NeoForge-1.20.5/src/main/java/com/example/examplemod/entity/FakeGlassEntity.java) that uses the `DynamicGeoEntityRenderer` to show per-bone texture handling
* A [Parasite Entity](https://github.com/bernie-g/geckolib-examples/tree/NeoForge-1.20.5/src/main/java/com/example/examplemod/entity/ParasiteEntity.java) That shows multiple controllers working together for a basic walking & attacking creature
* A [Car Entity](https://github.com/bernie-g/geckolib-examples/tree/NeoForge-1.20.5/src/main/java/com/example/examplemod/entity/RaceCarEntity.java) That shows usage of animated textures
* A [Replaced Creeper Entity](https://github.com/bernie-g/geckolib-examples/tree/NeoForge-1.20.5/src/main/java/com/example/examplemod/entity/ReplacedCreeperEntity.java) That shows how to use the [GeoReplacedEntityRenderer](https://github.com/bernie-g/geckolib/blob/multiloader-but-for-real-this-time/common/src/main/java/software/bernie/geckolib/renderer/GeoReplacedEntityRenderer.java) to replace existing non-geckolib entity models

## Blocks
GeckoLib has the [Gecko Habitat](https://github.com/bernie-g/geckolib-examples/tree/NeoForge-1.20.5/src/main/java/com/example/examplemod/block/entity/GeckoHabitatBlockEntity.java) and [Fertilizer](https://github.com/bernie-g/geckolib-examples/tree/NeoForge-1.20.5/src/main/java/com/example/examplemod/block/entity/FertilizerBlockEntity.java) example block models. The Habitat is a static single-animation block and the Fertilizer switches models, textures, and animations based on the current rain state. 

## Items
The [`JackInTheBoxItem`](https://github.com/bernie-g/geckolib-examples/tree/NeoForge-1.20.5/src/main/java/com/example/examplemod/item/JackInTheBoxItem.java) is an example animated item that plays music and an animation on right click.

## Armor
[`GeckoArmorItem`](https://github.com/bernie-g/geckolib-examples/tree/NeoForge-1.20.5/src/main/java/com/example/examplemod/item/GeckoArmorItem.java) and [`WolfArmorItem`](https://github.com/bernie-g/geckolib-examples/tree/NeoForge-1.20.5/src/main/java/com/example/examplemod/item/WolfArmorItem.java) are animated armor examples that plays an idle animation only when all 4 armor pieces are equipped.

## Replaced Entities
The [`ReplacedCreeperEntity`](https://github.com/bernie-g/geckolib-examples/tree/NeoForge-1.20.5/src/main/java/com/example/examplemod/entity/ReplacedCreeperEntity.java) is an example of a GeckoLib animated model dynamically replacing an existing vanilla entity model

</details>