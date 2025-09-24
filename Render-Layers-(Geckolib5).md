Like all vanilla renderers, GeckoLib allows for additional layers of rendering over its normal rendering operations.

This is done through [GeoRenderLayer](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/renderer/layer/GeoRenderLayer.java) instances.

# Usage
When instantiating your renderer, you can add a new layer to be called at render time to render additional content.
This is done by calling `addRenderLayer`, and passing a new instance of your layer renderer to it.

Each GeoLayer will be called to render once, immediately after the main renderer has run.

## Example Usage
```java
public class ExampleRenderer<R extends LivingEntityRenderState & GeoRenderState> extends GeoEntityRenderer<ExampleEntity, R> {
	public ExampleRenderer(EntityRendererProvider.Context renderManager) {
		super(renderManager, new ExampleEntityModel());

		addRenderLayer(new ExampleGeoRenderLayer(this));
	}
}
```

# Custom Data
If you need custom data from the animatable at render time, you will need to add that data to the `RenderState` so that it is available.

This can be done via overriding [addRenderData](https://github.com/bernie-g/geckolib/blob/86d19ac8fe2262c4e82fd3ab6e76002bc1188270/common/src/main/java/software/bernie/geckolib/renderer/layer/GeoRenderLayer.java#L78) in your `GeoLayer` and add it there.

> [!NOTE]
> If you are attempting to re-render the same model in your GeoLayer's `#render` method, then make sure you call `#reRender`, so that GeckoLib knows you're just rendering for a GeoLayer, and not a full render pass

# Built-In Render Layers
GeckoLib has a number of built-in GeoRenderLayers for ease of use, most of which require fairly minimal to no setup to use.

<details>
<summary>AutoGlowingGeoLayer</summary>

## [AutoGlowingGeoLayer](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/renderer/layer/AutoGlowingGeoLayer.java)
This GeoLayer is used for quickly adding easy-to-use emissive rendering to all GeckoLib Animatables.

You do not normally need to override any methods to use this class. Simply add it to your renderer, and make sure your animatable's texture has a [glowmask](https://github.com/bernie-g/geckolib/wiki/Emissive-Textures-(Geckolib5)) texture present.

</details>
<details>
<summary>BlockAndItemGeoLayer</summary>

## [BlockAndItemGeoLayer](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/renderer/layer/BlockAndItemGeoLayer.java)
This is a generified built-in GeoLayer that allows for rendering `BlockStates` or `ItemStacks` at a given bone(s) position.\
It is an abstract class, relying on passing a defined list of bones and their associated [RenderData](https://github.com/bernie-g/geckolib/blob/999a39c6e9f9b70e8b52ba3aae6097f45e8125f0/common/src/main/java/software/bernie/geckolib/renderer/layer/BlockAndItemGeoLayer.java#L66)

There are a few key methods to override for this class:

### [`getRelevantBones`](https://github.com/bernie-g/geckolib/blob/86d19ac8fe2262c4e82fd3ab6e76002bc1188270/common/src/main/java/software/bernie/geckolib/renderer/layer/BlockAndItemGeoLayer.java#L42)
Override this method to return a list of `RenderData` objects that contain the relevant information related to which bones will be handled for rendering and their associated rendering information.

### [`addRenderData`](https://github.com/bernie-g/geckolib/blob/86d19ac8fe2262c4e82fd3ab6e76002bc1188270/common/src/main/java/software/bernie/geckolib/renderer/layer/BlockAndItemGeoLayer.java#L57)
Override this method to add any associated render data to the `RenderState` for rendering this layer as needed.

</details>
<details>
<summary>CustomBoneTextureGeoLayer</summary>

## [CustomBoneTextureGeoLayer](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/renderer/layer/CustomBoneTextureGeoLayer.java)
This is the functional equivalent to the old `Dynamic` renderers from GeckoLib4. These are a significant performance improvement however, as they don't 
interrupt the buffer flow, and only render for a pre-defined bone.

This layer automatically attempts to re-size the given texture to the bone it applies to, making it more flexible.

### Usage

```java
addRenderLayer(new CustomBoneTextureGeoLayer(this, 
               "dynamic_bone", 
               ResourceLocation.fromNamespaceAndPath(ExampleMod.MOD_ID, "textures/entity/example_entity_custom_bone.png")));
```

You can also override `#getRenderType` in the layer to modify the RenderType this bone renders with

</details>
<details>
<summary>ItemArmorGeoLayer</summary>

## [ItemArmorGeoLayer](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/renderer/layer/ItemArmorGeoLayer.java)
A built-in GeoLayer that is designed to automatically render either vanilla-style or GeckoLib-style armour on your GeoAnimatable.
It's not perfect, since models don't always align correctly, but it does a pretty good job.

It relies on you passing in a list of [RenderData](https://github.com/bernie-g/geckolib/blob/999a39c6e9f9b70e8b52ba3aae6097f45e8125f0/common/src/main/java/software/bernie/geckolib/renderer/layer/ItemArmorGeoLayer.java#L89) arguments, defining the armour pieces, their slot, and associated model part.

The positioning/rotation/scale of the armor piece is defined by the __FIRST__ cube in the associated ModelPart or GeoBone.
Ensure your main bone shape is defined by the first cube for correct usage

### Usage

```java
addRenderLayer(new ItemArmorGeoLayer<>(this, context) {
    private final List<RenderData> BONES = List.of(RenderData.head(HELMET_BONE), RenderData.body(CHESTPLATE_BONE),
                                                   RenderData.leftArm(LEFT_SLEEVE_BONE), RenderData.rightArm(RIGHT_SLEEVE_BONE),
                                                   RenderData.leftLeg(LEFT_ARMOR_LEG_BONE), RenderData.rightLeg(RIGHT_ARMOR_LEG_BONE),
                                                   RenderData.leftFoot(LEFT_BOOT_BONE), RenderData.rightFoot(RIGHT_BOOT_BONE));

    @Override
    protected List<RenderData> getRelevantBones(R renderState, BakedGeoModel model) {
        return BONES;
    }
});
```

</details>
<details>
<summary>ItemInHandGeoLayer</summary>

## [ItemInHandGeoLayer](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/renderer/layer/ItemInHandGeoLayer.java)
A helpful built-in GeoLayer for rendering the items held in the hands of the GeoEntity being rendered. Automatically handles item retrieval, transformations, and positioning.\
The only thing you need to do is put a tiny invisible, empty bone at the "holding" position of each hand. GeckoLib recommends calling these `"RightHandItem"` and `"LeftHandItem"`, but 
you can use your own names if you want, using the alternate constructor.

### Usage

```java
addRenderLayer(new ItemInHandGeoLayer(this));
```

</details>
<details>
<summary>TextureLayerGeoLayer</summary>

## [TextureLayerGeoLayer](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/renderer/layer/TextureLayerGeoLayer.java)
A basic built-in GeoLayer for rendering an additional texture layer over your animatable. You might use this for things like dynamic secondary skin layers or custom overlays.

### Usage

```java
addRenderLayer(new TextureLayerGeoLayer<>(this,
               ResourceLocation.fromNamespaceAndPath(ExampleMod.MOD_ID, "textures/entity/glasses.png"),
               RenderType::armorCutoutNoCull));
```

</details>