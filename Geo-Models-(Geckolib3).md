Geo models are GeckoLib's way of tying together your animatable's resource (json) files, its animation handling, and various other miscellaneous data.

All animatable objects in GeckoLib have a Geo Model of some kind, and as such it is required that you create one for each that you make.

# Creating a Geo Model
To create a new Geo Model, simply make a class that extends `AnimatedGeoModel`, then implement all the required methods:

## getModelResource
This method should return the `ResourceLocation` path to your `.geo.json` model file for this animatable


In GeckoLib, models are the glue that puts together your models, animations, and textures.
A standard model class is very simple and can be reused.

To create a model class, extend `AnimatedGeoModel` and implement all the required methods.

The class should look like this:

<details>
<summary>Forge</summary>

```java
public class JackInTheBoxModel extends AnimatedGeoModel<JackInTheBoxItem> {
	private static final ResourceLocation modelResource = new ResourceLocation(GeckoLib.ModID, "geo/jack.geo.json");
	private static final ResourceLocation textureResource = new ResourceLocation(GeckoLib.ModID, "textures/item/jack.png");
	private static final ResourceLocation animationResource = new ResourceLocation(GeckoLib.ModID, "animations/jackinthebox.animation.json");

	@Override
	public ResourceLocation getModelLocation(JackInTheBoxItem object) {
		return modelResource;
	}

	@Override
	public ResourceLocation getTextureLocation(JackInTheBoxItem object) {
		return textureResource;
	}

	@Override
	public ResourceLocation getAnimationFileLocation(JackInTheBoxItem object) {
		return animationResource;
	}
}
```

</details>

<details>
<summary>Fabric/Quilt</summary>

```java
public class JackInTheBoxModel extends AnimatedGeoModel<JackInTheBoxItem> {
	private static final Identifier modelResource = new Identifier(GeckoLib.ModID, "geo/jack.geo.json");
	private static final Identifier textureResource = new Identifier(GeckoLib.ModID, "textures/item/jack.png");
	private static final Identifier animationResource = new Identifier(GeckoLib.ModID, "animations/jackinthebox.animation.json");

	@Override
	public Identifier getModelResource(JackInTheBoxItem object) {
		return modelResource;
	}

	@Override
	public Identifier getTextureResource(JackInTheBoxItem object) {
		return textureResource;
	}

	@Override
	public Identifier getAnimationResource(JackInTheBoxItem animatable) {
		return animationResource;
	}
}
```

</details>

Each of these methods handles the location of the model, texture, and animation file, respectively.

# File Locations
Your resources cannot go just in any directory. Otherwise, GeckoLib will not be able to find them during the resource scanning phase. Make sure all your resources are in the correct folder. This is strict because GeckoLib can load your models at runtime, making it easier for people to override your models/animations in resource packs. We also recommend storing the resources with constants like in the examples above.

## Models (.geo.json)
Model files have to go in `resources/assets/<modid>/geo`. They can also be in any subdirectory of the geo folder, so feel free to organize your models however you wish. 

## Animation Files (.animation.json)
Animation files have to go in `resources/assets/<modid>/animations`. Similarly to model files, animations can go in any subfolder of `/animations`

## Textures (.png)
Textures are the same as in vanilla. They must go in `resources/assets/<modid>/textures`, or any subdirectory of that folder.

