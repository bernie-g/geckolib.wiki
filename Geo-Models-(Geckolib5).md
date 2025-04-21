Geo models are GeckoLib's way of tying together your animatable's resource (json) files, its animation handling, and various other miscellaneous data.

All animatable objects in GeckoLib have a Geo Model of some kind, and as such it is required that you create one for each that you make.

## Creating a Geo Model
To create a new `Geo Model`, simply make a class that extends [GeoModel](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/model/GeoModel.java), then implement all the required methods:

#### getModelResource
This method should return the relative `ResourceLocation` path to your model `json` file for this animatable

#### getTextureResource
This method should return the relative `ResourceLocation` path to your texture file for this animatable

#### getAnimationResource
This method should return the relative `ResourceLocation` path to your animation `json` file for this animatable

> [!TIP]
> GeckoLib has built-in GeoModel classes called `Defaulted` GeoModels. It is *highly* recommended that you use one of these

<details>
<summary>Example Defaulted Geo Model</summary>
The below example is for an entity, but there are equivalent Defaulted models for other geo object types, and you can always make your own by extending `DefaultedGeoModel`.

```java
public class ExampleModel extends DefaultedEntityGeoModel<ExampleEntity> {
	public ExampleModel() {
		super(ResourceLocation.fromNamespaceAndPath(MyMod.MOD_ID, "example"));
	}
}
```

This creates a GeoModel, looking for the following paths:
- Model: `assets/<modid>/geckolib/models/entity/example.geo.json`
- Animations: `assets/<modid>/geckolib/animations/entity/example.animation.json`
- Textures: `assets/<modid>/textures/entity/example.png`

</details>
<details>
<summary>Example Base Geo Model</summary>

```java
public class ExampleModel extends GeoModel<ExampleItem> {
	private final ResourceLocation model = ResourceLocation.fromNamespaceAndPath(MyMod.MOD_ID, "example");
	private final ResourceLocation animations = ResourceLocation.fromNamespaceAndPath(MyMod.MOD_ID, "example");
	private final ResourceLocation texture = ResourceLocation.fromNamespaceAndPath(MyMod.MOD_ID, "textures/item/example.png");

	@Override
	public ResourceLocation getModelLocation(GeoRenderState renderState) {
		return this.model;
	}

	@Override
	public ResourceLocation getAnimationResource(T animatable) {
		return this.animations;
	}

	@Override
	public ResourceLocation getTextureLocation(GeoRenderState renderState) {
		return this.texture;
	}
}
```

</details>

# File Locations
As a minimum, GeckoLib requires that your asset (model, texture, animation) files be in certain directories in your resources folder. This is to allow for GeckoLib to easily find them. Once they are in these directories however, you are free to put them in any sub-directory of that folder, as long as your `GeoModel` instance's methods reflect those locations.

## Models (.geo.json)
Model files have to go in `resources/assets/<modid>/geckolib/models`, or in any sub-directory thereof. 

## Animation Files (.animation.json)
Animation files have to go in `resources/assets/<modid>/geckolib/animations`, or in any sub-directory thereof.

## Textures (.png)
Textures are the same as in vanilla. They must go in `resources/assets/<modid>/textures`, or in any sub-directory thereof.