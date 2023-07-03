# Pre-word
When making your armor model in Blockbench, ensure you have selected the `Armor` model type in the `Geckolib Model Settings` panel in the `File` menu.
This is critical to ensure that Blockbench generates the correct project template and output files for you when finished.

# Steps
Creating a GeckoLib armor requires the following steps:
1. [Creating your Blockbench Model](https://github.com/bernie-g/geckolib/wiki/Making-Your-Models-(Blockbench))
2. [Creating your Geo Model](https://github.com/bernie-g/geckolib/wiki/Geo-Models-(Geckolib3))
3. Creating your item display json
4. Creating your Item class
5. Creating and registering your renderer

Steps #1 and #2 will not be covered on this page, instead visit their respective links for info.
This page will focus on steps #3, #4, and #5

## Full Video Guides
<a href="http://www.youtube.com/watch?v=aYHkKm4As6Y"><img src="http://img.youtube.com/vi/aYHkKm4As6Y/0.jpg" width="220"></a>
<a href="http://www.youtube.com/watch?v=sKYxOSiINuw"><img src="http://img.youtube.com/vi/sKYxOSiINuw/0.jpg" width="220"></a>

# The Item Class
<details>
<summary>Forge</summary>

Armor item classes are created the exact same way normal animatable item classes are. Because of this, you'll want to look at the [Geckolib Items](https://github.com/bernie-g/geckolib/wiki/Geckolib-Items-(Geckolib3)) page for instructions on creating the class.

The only difference to normal items is that we should extend [`GeoArmorItem`](https://github.com/bernie-g/geckolib/blob/1.19/Forge/src/main/java/software/bernie/geckolib3/item/GeoArmorItem.java) instead. This handles the rendering callback for you.
If for some reason you're unable to extend GeoArmorItem, you will need to re-implement the functionality that `GeoArmorItem` contains.

## Example Armor Item Class
```java
public class ExampleArmorItem extends GeoArmorItem implements IAnimatable {
    protected static final AnimationBuilder IDLE_ANIM = new AnimationBuilder().addAnimation("misc.idle", true);

    private final AnimationFactory factory = GeckoLibUtil.createFactory(this);
    
    public ExampleArmorItem(ArmorMaterial armorMaterial, EquipmentSlot slot, Properties properties) {
        super(armorMaterial, slot, properties);
    }
    
    private <T extends ExampleArmorItem> PlayState idleAnimController(final AnimationEvent<T> event) {
        event.getController().setAnimation(IDLE_ANIM);

        return PlayState.CONTINUE;
    }
    
    @Override
    public void registerControllers(AnimationData data) {
        data.addAnimationController(new AnimationController(this, "Idle Controller", 0, this::idleAnimController));
    }
    
    @Override
    public AnimationFactory getFactory() {
        return this.factory;
    }
}
```

</details>

<details>
<summary>Fabric</summary>

Armor item classes are created the exact same way normal animatable item classes are. Because of this, you'll want to look at the [Geckolib Items](https://github.com/bernie-g/geckolib/wiki/Geckolib-Items-(Geckolib3)) page for instructions on creating the class.

The only difference to normal items is that we normally extend [`GeoArmorItem`](https://github.com/bernie-g/geckolib/blob/1.19/Forge/src/main/java/software/bernie/geckolib3/item/GeoArmorItem.java) or some subclass thereof instead, as is standard for armor.

## Example Armor Item Class
```java
public class ExampleArmorItem extends ArmorItem implements IAnimatable {
    protected static final AnimationBuilder IDLE_ANIM = new AnimationBuilder().addAnimation("misc.idle", true);

    private final AnimationFactory factory = GeckoLibUtil.createFactory(this);
    
    public ExampleArmorItem(ArmorMaterial armorMaterial, EquipmentSlot slot, Properties properties) {
        super(armorMaterial, slot, properties);
    }
    
    private <T extends ExampleArmorItem> PlayState idleAnimController(final AnimationEvent<T> event) {
        event.getController().setAnimation(IDLE_ANIM);

        return PlayState.CONTINUE;
    }
    
    @Override
    public void registerControllers(AnimationData data) {
        data.addAnimationController(new AnimationController(this, "Idle Controller", 0, this::idleAnimController));
    }
    
    @Override
    public AnimationFactory getFactory() {
        return this.factory;
    }
}
```

</details>

## Creating an Armor Renderer

Out of all the GeoRenderers, `GeoArmorRenderer` requires the most work. After you create your renderer, you need to make sure ever armor bone matches up to the GeckoLib armor bone names. By default, the bones have the same names as the blockbench template, but if you want to modify them, set their names in the constructor.

**Forge/Fabric 1.18.2/1.19.2**

```java
    public class PotatoArmorRenderer extends GeoArmorRenderer<PotatoArmorItem> {
    	public PotatoArmorRenderer() {
    		super(new PotatoArmorModel());
    
    		//These values are what each bone name is in blockbench. So if your head bone is named "bone545", 
    		// make sure to do this.headBone = "bone545";
    		
    		// The default values are the ones that come with the default armor template in the geckolib blockbench plugin.
    		this.headBone = "helmet";
    		this.bodyBone = "chestplate";
    		this.rightArmBone = "rightArm";
    		this.leftArmBone = "leftArm";
    		this.rightLegBone = "rightLeg";
    		this.leftLegBone = "leftLeg";
    		this.rightBootBone = "rightBoot";
    		this.leftBootBone = "leftBoot";
    	}
    }
```
    
### Registering the Armor Renderer
As of changes to how armor rendering works it is now required to register a supplier and not an instance of a armor renderer.
However, you can still use the registration using an instance. For this to work the armor renderer class **must** feature a constructor without any arguments, otherwise it won't work.

This registration change only affects forge cause the bug did not exist for fabric.

**Forge 1.18.2/1.19.2**

```java
    @SubscribeEvent
    public static void registerRenderers(final EntityRenderersEvent.AddLayers event) {
        GeoArmorRenderer.registerArmorRenderer(PotatoArmorItem.class, () -> new PotatoArmorRenderer());
    }
```

**Fabric 1.18.2/1.19.2**

```java
    @Override
    public void onInitializeClient() {
        GeoArmorRenderer.registerArmorRenderer(new PotatoArmorRenderer(), ItemRegistry.POTATO_HEAD,
					ItemRegistry.POTATO_CHEST, ItemRegistry.POTATO_LEGGINGS, ItemRegistry.POTATO_BOOTS);
    }
```