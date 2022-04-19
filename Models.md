# Models (Forge/Fabric 1.18.2 and older)
In Geckolib, models are the glue that put together your models, animations, and textures.
A standard model class is very simple and can be reused.

To create a model class extend `AnimatedGeoModel` and implement all the required methods.

The class should look like this:
```java
public class JackInTheBoxModel extends AnimatedGeoModel<JackInTheBoxItem>
{
	@Override
	public ResourceLocation getModelLocation(JackInTheBoxItem object)
	{
		return new ResourceLocation(GeckoLib.ModID, "geo/jack.geo.json");
	}

	@Override
	public ResourceLocation getTextureLocation(JackInTheBoxItem object)
	{
		return new ResourceLocation(GeckoLib.ModID, "textures/item/jack.png");
	}

	@Override
	public ResourceLocation getAnimationFileLocation(JackInTheBoxItem object)
	{
		return new ResourceLocation(GeckoLib.ModID, "animations/jackinthebox.animation.json");
	}
}
```

Each of these methods handles the location of the model, texture, and animation file respectively.

**NOTE:**

If you want to reuse a model class for say both an entity animation and an item animation, simply remove the generic parameter of AnimatedGeoModel and use the raw type.

**FABRIC:**

In fabric (yarn), a `ResourceLocation` is called an `Identifier`

# Models (Quilt)

Quilt is using the fixed mappings that are going to be in 1.19+ with Geckolib 4.0 in order to fix Mojmapping issues. (This will not be ported to Fabric 1.18.2 to avoid breaking released mods)

To create a model class extend `AnimatedGeoModel` and implement all the required methods.

The class should look like this:
```java
public class JackInTheBoxModel extends AnimatedGeoModel<JackInTheBoxItem> {
	@Override
	public Identifier getModelResource(JackInTheBoxItem object) {
		return new Identifier(GeckoLib.ModID, "geo/jack.geo.json");
	}

	@Override
	public Identifier getTextureResource(JackInTheBoxItem object) {
		return new Identifier(GeckoLib.ModID, "textures/item/jack.png");
	}

	@Override
	public Identifier getAnimationResource(JackInTheBoxItem animatable) {
		return new Identifier(GeckoLib.ModID, "animations/jackinthebox.animation.json");
	}
}
```

## Resource Locations
Your resources cannot go in any directory, otherwise geckolib will not be able to find them during the resource scanning phase. Make sure all your resources are in the correct folder. The reason this is strict is so that geckolib can load your models at runtime and make it easier for people overriding your models/animations in resource packs.

### Models (.geo.json)
Model files have to go in `resources/assets/<modid>/geo`. They can also be in any subdirectory of the geo folder, so feel free to organize your models however you wish. 

### Animation Files (.animation.json)
Animation files have to go in `resources/assets/<modid>/animations`. Similarly to model files, animations can go in any subfolder of `/animations`

### Textures (.png)
Textures are the same as in vanilla. They must go in `resources/assets/<modid>/textures`, or any subdirectory of that folder.

