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

## [ItemArmorGeoLayer](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/renderer/layer/ItemArmorGeoLayer.java)
This is a GeoRenderLayer for adding worn-item rendering to a GeckoLib entity.

There are a few key methods to override for this class:

### [`getEquipmentSlotForBone`](https://github.com/bernie-g/geckolib/blob/749fd12dcb0da75cd64d02a659b7865964b2f956/common/src/main/java/software/bernie/geckolib/renderer/layer/ItemArmorGeoLayer.java#L78)
This method should be overridden to return the `EquipmentSlot` that the bone should correlate to (I.E. the torso bone should return the `CHEST` EquipmentSlot).
If the bone doesn't correlate to any EquipmentSlot for rendering, then return the `super` call.

### [`getModelPartForBone`](https://github.com/bernie-g/geckolib/blob/749fd12dcb0da75cd64d02a659b7865964b2f956/common/src/main/java/software/bernie/geckolib/renderer/layer/ItemArmorGeoLayer.java#L95)
This method should be overridden to return the relevant `ModelPart` from the provided `HumanoidModel` to the `GeoBone` provided. (I.E. the torso bone should return the `body` ModelPart).
If the bone doesn't correlate to any ModelPart for rendering, then return the `super` call.

### [`getArmorItemForBone`](https://github.com/bernie-g/geckolib/blob/749fd12dcb0da75cd64d02a659b7865964b2f956/common/src/main/java/software/bernie/geckolib/renderer/layer/ItemArmorGeoLayer.java#L105C22-L105C41)
This method should be overriden to return the relevant `ItemStack` for the `GeoBone` provided. (I.E. The torso bone should return the chestplate ItemStack).
If the bone doesn't correlate to any ItemStack for rendering, then return the `super` call.

**NOTE:** This render layer relies on using the __first__ cube in your GeoBone to determine the position and size of the rendered armor piece. Do not return an ItemStack for a bone with no cubes in it, and ensure the bone you are returning for is specifically the one the armor piece should be rendering on, and not any of its children or parents.