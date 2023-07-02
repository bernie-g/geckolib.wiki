# Pre-word
When making your armor model in Blockbench, ensure you have selected the `Armor` model type in the `Geckolib Model Settings` panel in the `File` menu.
This is critical to ensure that Blockbench generates the correct project template and output files for you when finished.

# Steps
Creating a GeckoLib armor requires the following steps:
1. [Creating your Blockbench Model](https://github.com/bernie-g/geckolib/wiki/Making-Your-Models-(Blockbench))
2. [Creating your Geo Model](https://github.com/bernie-g/geckolib/wiki/Geo-Models-(Geckolib3))
3. Creating your item display json
4. Creating your GeoArmorItem class
5. Creating and registering your renderer

Steps #1 and #2 will not be covered on this page, instead visit their respective links for info.
This page will focus on steps #3, #4, and #5

## Full Video Guides
<a href="http://www.youtube.com/watch?v=aYHkKm4As6Y"><img src="http://img.youtube.com/vi/aYHkKm4As6Y/0.jpg" width="220"></a>
<a href="http://www.youtube.com/watch?v=sKYxOSiINuw"><img src="http://img.youtube.com/vi/sKYxOSiINuw/0.jpg" width="220"></a>

# Armor Animations
To create animated armor you must first create an Item that extends `GeoArmorItem` and implements [`IAnimatable`](https://github.com/bernie-g/geckolib-core/blob/master/src/main/java/software/bernie/geckolib3/core/IAnimatable.java)

Similarly to Items, make sure to follow the [guidelines when animating singleton objects](https://github.com/bernie-g/geckolib/wiki/Item-Animations#the-singleton-issue)

**Forge 1.18.2/1.19.2**

```java
    public class PotatoArmorItem extends GeoArmorItem implements IAnimatable {
    	private AnimationFactory factory = GeckoLibUtil.createFactory(this);
    
    	public PotatoArmorItem(ArmorMaterial materialIn, EquipmentSlot slot, Properties builder) {
    		super(materialIn, slot, builder.tab(GeckoLibMod.geckolibItemGroup));
    	}
    
    	private <P extends IAnimatable> PlayState predicate(AnimationEvent<P> event) {
            event.getController().setAnimation(new AnimationBuilder().addAnimation("animation.potato_armor.new", EDefaultLoopTypes.LOOP));
    	    return PlayState.CONTINUE;
    	}
    
    	@Override
    	public void registerControllers(AnimationData data) {
    		data.addAnimationController(new AnimationController(this, "controller", 20, this::predicate));
    	}
    
    	@Override
    	public AnimationFactory getFactory() {
    		return this.factory;
    	}
    }
```

**Fabric 1.18.2/1.19.2**

```java
    public class PotatoArmorItem extends ArmorItem implements IAnimatable  {
        private AnimationFactory factory = GeckoLibUtil.createFactory(this);
    
        public PotatoArmorItem(ArmorMaterial materialIn, EquipmentSlot slot, Item.Settings builder)  {
            super(materialIn, slot, builder.group(GeckoLibMod.geckolibItemGroup));
        }
    
    	private <P extends IAnimatable> PlayState predicate(AnimationEvent<P> event) {
            event.getController().setAnimation(new AnimationBuilder().addAnimation("animation.potato_armor.new", EDefaultLoopTypes.LOOP));
    	    return PlayState.CONTINUE;
    	}
    
        @Override
        public void registerControllers(AnimationData data) {
            data.addAnimationController(new AnimationController(this, "controller", 20, this::predicate));
        }
    
        @Override
        public AnimationFactory getFactory() {
            return this.factory;
        }
    }
```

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