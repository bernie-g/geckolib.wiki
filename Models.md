# Models (Forge/Fabric 1.18.2 and older)
In Geckolib, models are the glue that puts together your models, animations, and textures.
A standard model class is very simple and can be reused.

To create a model class, extend `AnimatedGeoModel` and implement all the required methods.

The class should look like this:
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

Each of these methods handles the location of the model, texture, and animation file, respectively.

**NOTE:**

If you want to reuse a model class for an entity animation and an item animation, remove the generic parameter of AnimatedGeoModel and use the raw type.

**FABRIC:**

In fabric (yarn), a `ResourceLocation` is called an `Identifier`

# Models (Quilt/1.19+)
In Geckolib, models are the glue that puts together your models, animations, and textures.
A standard model class is very simple and can be reused.

To create a model class, extend `AnimatedGeoModel` and implement all the required methods.

The class should look like this:
```java
public class JackInTheBoxModel extends AnimatedGeoModel<JackInTheBoxItem> {
	private static final ResourceLocation modelResource = new ResourceLocation(GeckoLib.ModID, "geo/jack.geo.json");
	private static final ResourceLocation textureResource = new ResourceLocation(GeckoLib.ModID, "textures/item/jack.png");
	private static final ResourceLocation animationResource = new ResourceLocation(GeckoLib.ModID, "animations/jackinthebox.animation.json");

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

Each of these methods handles the location of the model, texture, and animation file, respectively.

**NOTE:**

If you want to reuse a model class for an entity animation and an item animation, remove the generic parameter of AnimatedGeoModel and use the raw type.

**FABRIC:**

In fabric (yarn), a `ResourceLocation` is called an `Identifier`

## Resource Locations
Your resources cannot go just in any directory. Otherwise, GeckoLib will not be able to find them during the resource scanning phase. Make sure all your resources are in the correct folder. This is strict because GeckoLib can load your models at runtime, making it easier for people to override your models/animations in resource packs. We also recommend storing the resources with constants like in the examples above.

### Models (.geo.json)
Model files have to go in `resources/assets/<modid>/geo`. They can also be in any subdirectory of the geo folder, so feel free to organize your models however you wish. 

### Animation Files (.animation.json)
Animation files have to go in `resources/assets/<modid>/animations`. Similarly to model files, animations can go in any subfolder of `/animations`

### Textures (.png)
Textures are the same as in vanilla. They must go in `resources/assets/<modid>/textures`, or any subdirectory of that folder.

