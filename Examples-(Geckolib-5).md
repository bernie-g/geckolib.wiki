# Examples
GeckoLib comes with several example implementations of its various features.

## Note
Geckolib contains its example implementations in their [own repository](https://github.com/bernie-g/geckolib-examples), built as an example multiloader mod project.

These were designed to be barebones implementations, so that implementation details can be seen with minimal fluff.

## Entities
GeckoLib has 8 example entities: 
* A [Bat](https://github.com/bernie-g/geckolib-examples/blob/Multiloader-1.21.5/common/src/main/java/com/example/examplemod/entity/BatEntity.java) that uses molang for all its animations, as well as showcasing worldspace bone positioning and head turning
* A [Vehicle](https://github.com/bernie-g/geckolib-examples/blob/Multiloader-1.21.5/common/src/main/java/com/example/examplemod/entity/BikeEntity.java) that showcases some more advanced molang queries 
* An [Abstract Entity](https://github.com/bernie-g/geckolib-examples/blob/Multiloader-1.21.5/common/src/main/java/com/example/examplemod/entity/CoolKidEntity.java) that showcases how to use GeoLayers with Geckolib models
* The [Dynamic Entity](https://github.com/bernie-g/geckolib-examples/blob/Multiloader-1.21.5/common/src/main/java/com/example/examplemod/entity/DynamicExampleEntity.java) that showcases the extra features when using the [DynamicGeoEntityRenderer](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/renderer/specialty/DynamicGeoEntityRenderer.java).
* A [Fake Glass Entity](https://github.com/bernie-g/geckolib-examples/blob/Multiloader-1.21.5/common/src/main/java/com/example/examplemod/entity/FakeGlassEntity.java) that uses the `DynamicGeoEntityRenderer` to show per-bone texture handling
* A [Parasite Entity](https://github.com/bernie-g/geckolib-examples/blob/Multiloader-1.21.5/common/src/main/java/com/example/examplemod/entity/ParasiteEntity.java) That shows multiple controllers working together for a basic walking & attacking creature
* A [Car Entity](https://github.com/bernie-g/geckolib-examples/blob/Multiloader-1.21.5/common/src/main/java/com/example/examplemod/entity/RaceCarEntity.java) That shows usage of animated textures
* A [Replaced Creeper Entity](https://github.com/bernie-g/geckolib-examples/blob/Multiloader-1.21.5/common/src/main/java/com/example/examplemod/entity/ReplacedCreeperEntity.java) That shows how to use the [GeoReplacedEntityRenderer](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/renderer/GeoReplacedEntityRenderer.java) to replace existing non-geckolib entity models

## Blocks
GeckoLib has the [Gecko Habitat](https://github.com/bernie-g/geckolib-examples/blob/Multiloader-1.21.5/common/src/main/java/com/example/examplemod/block/entity/GeckoHabitatBlockEntity.java) and [Fertilizer](https://github.com/bernie-g/geckolib-examples/blob/Multiloader-1.21.5/common/src/main/java/com/example/examplemod/block/entity/FertilizerBlockEntity.java) example block models. The Habitat is a static single-animation block and the Fertilizer switches models, textures, and animations based on the current rain state. 

## Items
The [`JackInTheBoxItem`](https://github.com/bernie-g/geckolib-examples/blob/Multiloader-1.21.5/common/src/main/java/com/example/examplemod/item/JackInTheBoxItem.java) is an example animated item that plays music and an animation on right click.

## Armor
[`GeckoArmorItem`](https://github.com/bernie-g/geckolib-examples/blob/Multiloader-1.21.5/common/src/main/java/com/example/examplemod/item/GeckoArmorItem.java) and [`WolfArmorItem`](https://github.com/bernie-g/geckolib-examples/blob/Multiloader-1.21.5/common/src/main/java/com/example/examplemod/item/WolfArmorItem.java) are animated armor examples that plays an idle animation only when all 4 armor pieces are equipped.