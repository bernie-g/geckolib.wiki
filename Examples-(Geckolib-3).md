# Examples
GeckoLib includes several example implementations of its various features.

These are only present while in development environments, and can be accessed during debug runs or through the IDE in the [example package](https://github.com/bernie-g/geckolib/tree/1.19/Forge/src/main/java/software/bernie/example)

## Disabling Geckolib Dev Mode Only Examples
If for some reason you don't want GeckoLib to have its built-in example items/blocks/entities/etc while in dev, add the below property to your run configuration in your `build.gradle` file

`args '-Dgeckolib.disable_examples=true'`

## Entities
GeckoLib has 4 example entities: 
1. A [Bat](https://github.com/bernie-g/geckolib/blob/1.19/Forge/src/main/java/software/bernie/example/entity/GeoExampleEntity.java) that uses molang for all its animations 
2. A [Vehicle](https://github.com/bernie-g/geckolib/blob/1.19/Forge/src/main/java/software/bernie/example/entity/BikeEntity.java) that showcases some more advanced molang queries 
3. An [Abstract Entity](https://github.com/bernie-g/geckolib/blob/1.19/Forge/src/main/java/software/bernie/example/entity/LEEntity.java) that showcases how to use GeoLayers with Geckolib models, and 
4. The [Extended Render Entity](https://github.com/bernie-g/geckolib/blob/1.19/Forge/src/main/java/software/bernie/example/entity/ExtendedRendererEntity.java) that showcases the extra features when using the [ExtendedGeoEntityRenderer](https://github.com/bernie-g/geckolib/blob/1.19/Forge/src/main/java/software/bernie/geckolib3/renderers/geo/ExtendedGeoEntityRenderer.java). 

### Video Tutorials
<details>
<summary>Forge</summary>

#### Baby Entities
<a href="https://www.youtube.com/watch?v=OMuaxSKz-M8"><img src="http://img.youtube.com/vi/OMuaxSKz-M8/0.jpg" width="220"></a>

#### Variant Entities
<a href="https://www.youtube.com/watch?v=LqjpfAEzaOE"><img src="http://img.youtube.com/vi/LqjpfAEzaOE/0.jpg" width="220"></a>

#### Basic Swing Attack Animations
<a href="https://www.youtube.com/watch?v=p5DHJHBevPM"><img src="http://img.youtube.com/vi/p5DHJHBevPM/0.jpg" width="220"></a>

</details>

<details>
<summary>Fabric</summary>

#### Baby Entities
<a href="https://www.youtube.com/watch?v=dTdlpImqYAE"><img src="http://img.youtube.com/vi/dTdlpImqYAE/0.jpg" width="220"></a>

#### Variant Entities
<a href="https://www.youtube.com/watch?v=UZMvB_5Man0"><img src="http://img.youtube.com/vi/UZMvB_5Man0/0.jpg" width="220"></a>

#### Basic Swing Attack Animations
<a href="https://www.youtube.com/watch?v=_Ob2XCsfboI"><img src="http://img.youtube.com/vi/_Ob2XCsfboI/0.jpg" width="220"></a>

</details>

## Blocks
GeckoLib has the [Habitat](https://github.com/bernie-g/geckolib/blob/1.19/Forge/src/main/java/software/bernie/example/block/HabitatBlock.java) and [Fertilizer](https://github.com/bernie-g/geckolib/blob/1.19/Forge/src/main/java/software/bernie/example/block/FertilizerBlock.java) example block models. The Habitat is a static single-animation block and the Fertilizer switches models, textures, and animations based on the current rain state. 

## Items
The [`JackInTheBoxItem`](https://github.com/bernie-g/geckolib/blob/1.19/Forge/src/main/java/software/bernie/example/item/JackInTheBoxItem.java) is an example animated item that plays music and an animation on right click.

## Armor
The [`GeckoArmorItem`](https://github.com/bernie-g/geckolib/blob/1.19/Forge/src/main/java/software/bernie/example/item/GeckoArmorItem.java) is an animated armor example that plays an idle animation only when all 4 armor pieces are equipped.

## Replaced Entities
The [`ReplacedCreeperEntity`](https://github.com/bernie-g/geckolib/blob/1.19/Forge/src/main/java/software/bernie/example/entity/ReplacedCreeperEntity.java) is an example of a GeckoLib animated model dynamically replacing an existing vanilla entity model
