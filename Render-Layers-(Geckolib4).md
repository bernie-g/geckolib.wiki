Like all vanilla renderers, GeckoLib allows for additional layers of rendering over its normal rendering operations.

This is done through [GeoRenderLayer](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/renderer/layer/GeoRenderLayer.java) instances.

# Usage
When instantiating your renderer, you can add a new layer to be called at render time to render additional content.
This is done by calling `addRenderLayer`, and passing a new instance of your layer renderer to it.

## Example Usage
```java
public class ExampleRenderer extends GeoEntityRenderer<ExampleEntity> {
	public ExampleRenderer(EntityRendererProvider.Context renderManager) {
		super(renderManager, new ExampleEntityModel());

		addRenderLayer(new ExampleGeoRenderLayer(this));
	}
}
```

# Built-In Render Layers
GeckoLib has a number of built-in GeoRenderLayers for ease of use, most of which require fairly minimal to no setup to use.

<details>
<summary>AutoGlowingGeoLayer</summary>

## [AutoGlowingGeoLayer](https://github.com/bernie-g/geckolib/tree/1.21.1/common/src/main/java/software/bernie/geckolib/renderer/layer/AutoGlowingGeoLayer.java)
This GeoLayer is used for quickly adding easy-to-use emissive rendering to all GeckoLib Animatables.

You do not normally need to override any methods to use this class. Simply add it to your renderer, and make sure your animatable's texture has a [glowmask](https://github.com/bernie-g/geckolib/wiki/Emissive-Textures-(Geckolib4)) texture present.

</details>
<details>
<summary>BlockAndItemGeoLayer</summary>

## [BlockAndItemGeoLayer](https://github.com/bernie-g/geckolib/tree/1.21.1/common/src/main/java/software/bernie/geckolib/renderer/layer/BlockAndItemGeoLayer.java)
This is a GeoRenderLayer for adding ItemStack or Block rendering in/on GeckoLib animatables.

This is the render layer you'd use to render held items or blocks.

There are a few key methods to override for this class:

### [`getStackForBone`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/renderer/layer/BlockAndItemGeoLayer.java#L44)
This method should be overridden to return the ItemStack to render for specific bone(s).
If the provided bone isn't relevant to your needs, just return a `super` call.

### [`getBlockForBone`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/renderer/layer/BlockAndItemGeoLayer.java#L52)
This method should be overridden to return the BlockState to render for specific bone(s).
If the provided bone isn't relevant to your needs, just return a `super` call.

### [`getTransformTypeForStack`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/renderer/layer/BlockAndItemGeoLayer.java#L59)
This method can be overridden if rendering an ItemStack to alter the render perspective when rendering.

### [`renderStackForBone`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/renderer/layer/BlockAndItemGeoLayer.java#L99)
This method can be overridden if you need to manually manipulate the PoseStack or other parts of the rendering process for ItemStack rendering, such as if you need to adjust the angle or position of the ItemStack's rendering.

### [`renderBlockForBone`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/renderer/layer/BlockAndItemGeoLayer.java#L114)
This method can be overridden if you need to manually manipulate the PoseStack or other parts of the rendering process for BlockState rendering, such as if you need to adjust the angle or position of the BlockState's rendering.

</details>
<details>
<summary>FastBoneFilterGeoLayer</summary>

## [FastBoneFilterGeoLayer](https://github.com/bernie-g/geckolib/tree/1.21.1/common/src/main/java/software/bernie/geckolib/renderer/layer/FastBoneFilterGeoLayer.java)
This is a niche GeoLayer for manipulating specific bones on a model at render time.
Typically you'd use this if you wanted to hide specific bones based on certain conditions, but other manipulations are also possible.

Ensure that you reset the bone in the event your condition does **not** apply. For example, if you are hiding a bone under a certain condition, ensure you set it as visible when that condition is not met.

</details>
<details>
<summary>ItemArmorGeoLayer</summary>

## [ItemArmorGeoLayer](https://github.com/bernie-g/geckolib/tree/1.21.1/common/src/main/java/software/bernie/geckolib/renderer/layer/AutoGlowingGeoLayer.java)
This is a GeoRenderLayer for adding worn-item rendering to a GeckoLib entity.


There are a few key methods to override for this class:

### [`getEquipmentSlotForBone`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/renderer/layer/ItemArmorGeoLayer.java#L68)
This method should be overridden to return the `EquipmentSlot` that the bone should correlate to (I.E. the torso bone should return the `CHEST` EquipmentSlot).
If the bone doesn't correlate to any EquipmentSlot for rendering, then return the `super` call.

### [`getModelPartForBone`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/renderer/layer/ItemArmorGeoLayer.java#L85)
This method should be overridden to return the relevant `ModelPart` from the provided `HumanoidModel` to the `GeoBone` provided. (I.E. the torso bone should return the `body` ModelPart).
If the bone doesn't correlate to any ModelPart for rendering, then return the `super` call.

### [`getArmorItemForBone`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/renderer/layer/ItemArmorGeoLayer.java#L95)
This method should be overriden to return the relevant `ItemStack` for the `GeoBone` provided. (I.E. The torso bone should return the chestplate ItemStack).
If the bone doesn't correlate to any ItemStack for rendering, then return the `super` call.

**NOTE:** This render layer relies on using the __first__ cube in your GeoBone to determine the position and size of the rendered armor piece. Do not return an ItemStack for a bone with no cubes in it, and ensure the bone you are returning for is specifically the one the armor piece should be rendering on, and not any of its children or parents.

</details>