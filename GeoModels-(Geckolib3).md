Geo models are GeckoLib's way of tying together your animatable's resource (json) files, its animation handling, and various other miscellaneous data.

All animatable objects in GeckoLib have a Geo Model of some kind, and as such it is required that you create one for each that you make.

# Creating a Geo Model
To create a new `Geo Model`, simply make a class that extends [AnimatedGeoModel](https://github.com/bernie-g/geckolib/blob/1.19/Forge/src/main/java/software/bernie/geckolib3/model/AnimatedGeoModel.java), then implement all the required methods:

### getModelResource
This method should return the `ResourceLocation` path to your `.geo.json` model file for this animatable

### getTextureResource
This method should return the `ResourceLocation` path to your `.png` texture file for this animatable

### getAnimationResource
This method should return the `ResourceLocation` path to your `.animation.json` animation file for this animatable

## Examples
See below for some examples:

<details>
<summary>Forge Example</summary>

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
<summary>Fabric/Quilt Example</summary>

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

## File Locations
As a minimum, GeckoLib requires that your asset (model, texture, animation) files be in certain directories in your resources folder. This is to allow for GeckoLib to easily find them. Once they are in these directories however, you are free to put them in any sub-directory of that folder, as long as your `GeoModel` instance's methods reflect those locations.

### Models (.geo.json)
Model files have to go in `resources/assets/<modid>/geo`, or in any sub-directory thereof. 

### Animation Files (.animation.json)
Animation files have to go in `resources/assets/<modid>/animations`, or in any sub-directory thereof.

### Textures (.png)
Textures are the same as in vanilla. They must go in `resources/assets/<modid>/textures`, or in any sub-directory thereof.

