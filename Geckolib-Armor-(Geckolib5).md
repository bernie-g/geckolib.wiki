# Pre-word
When making your armor model in Blockbench, ensure you have selected the `Armor` model type in the `Geckolib Model Settings` panel in the `File` menu.
This is critical to ensure that Blockbench generates the correct project template and output files for you when finished.

# Table of Contents
- [Steps](#steps)
- [The Item Class](#the-item-class)
- [The Renderer](#the-renderer)
    - [Creating the Class](#creating-the-class)
    - [Example Renderer Class](#example-renderer-class)
- [Registering the Renderer](#registering-the-renderer)
- [Common Issues](#common-issues)
  - [I get an error saying `BipedEntityModel not found`](#i-get-an-error-saying-bipedentitymodel-not-found)

# Steps
Creating a GeckoLib armor requires the following steps:
1. [Creating your Blockbench Model](https://github.com/bernie-g/geckolib/wiki/Making-Your-Models-(Blockbench))
2. [Creating your Geo Model](https://github.com/bernie-g/geckolib/wiki/Geo-Models-(Geckolib5))
3. Creating your item json
4. Creating your item display json
5. Creating your item class
6. Creating and registering your renderer

Steps #1 and #2 will not be covered on this page, instead visit their respective links for info.\
Steps #3 and #4 are covered on the [Geckolib Items](https://github.com/bernie-g/geckolib/wiki/Geckolib-Items-(Geckolib5)) page\
This page will focus on steps #5 and #6

# The Item Class
Armor item classes are created the exact same way normal animatable item classes are. Because of this, you'll want to look at the [Geckolib Items](https://github.com/bernie-g/geckolib/wiki/Geckolib-Items-(Geckolib5)) page for instructions on creating the class.

The only difference to normal items is that we normally extend ArmorItem instead. This handles the equip functionality of armor for you.

## Example Armor Item Class
```java
public final class GeckoArmorItem extends Item implements GeoItem {
    // Create a custom DataTicket to check for the full set being worn
    // We will add this in our renderer
    public static final DataTicket<Boolean> HAS_FULL_SET_EFFECT = DataTicket.create("examplemod_has_full_set_effect", Boolean.class);
    
    private final AnimatableInstanceCache cache = GeckoLibUtil.createInstanceCache(this);

    public ExampleArmorItem(ArmorMaterial armorMaterial, ArmorType type, Properties properties) {
	super(properties.humanoidArmor(armorMaterial, type));
    }

    // Create our armor model/renderer for Fabric and return it
    @Override
    public void createGeoRenderer(Consumer<GeoRenderProvider> consumer) {
        consumer.accept(new GeoRenderProvider() {
            private GeoArmorRenderer<?> renderer;

            @Override
            public <T extends LivingEntity> HumanoidModel<?> getGeoArmorRenderer(@Nullable T livingEntity, ItemStack itemStack, @Nullable EquipmentSlot equipmentSlot, @Nullable HumanoidModel<T> original) {
                if(this.renderer == null)
                    this.renderer = new ExampleArmorRenderer();

                return this.renderer;
            }
        });
    }

    // Let's add our animation controller
    @Override
    public void registerControllers(AnimatableManager.ControllerRegistrar controllers) {
        controllers.add(new AnimationController<>(this, 20, animTest -> {
            // Play the animation if the full set is being worn, otherwise stop
            if (animTest.getData(HAS_FULL_SET_EFFECT))
                return animTest.setAndContinue(DefaultAnimations.IDLE);

            return PlayState.STOP;
        }));
    }

    @Override
    public AnimatableInstanceCache getAnimatableInstanceCache() {
        return this.cache;
    }
}
```

# The Renderer
## Creating the Class
By default, Geckolib armors operate on a humanoid model basis. This means that the expected format for an armour roughly resembles a humanoid in that it has two arms, two legs, two feet, a torso, and a head.
The default template for GeckoLib armour in Blockbench assumes this and automatically names all of your bones and positions them correctly.
If you need to make adjustments, you will need to override the relevant method(s) in the renderer to do so

To create the renderer, we need to create a class that extends `GeoArmorRenderer`, and provide it with a relevant `GeoModel` instance.

We do this by assigning the name of the bone (found in our geo.json, or as the name of the bone group in Blockbench) to each respective part of the renderer.
See below for example usage of this, with generic placeholder bone names.

### Example Renderer Class
```java
public final class ExampleArmorRenderer extends GeoArmorRenderer<ExampleArmorItem> {
    public ExampleArmorRenderer() {
        // Using DefaultedItemGeoModel like this puts our 'location' as item/armor/example armor in the assets folders.
        super(new DefaultedItemGeoModel<>(new ResourceLocation(ExampleMod.MOD_ID, "armor/example_armor"))); 
    }

    // Capture the full set effect state for later
    @Override
    public void addRenderData(ExampleArmorItem animatable, RenderData relatedObject, R renderState) {
        Set<Item> wornArmor = new ObjectOpenHashSet<>(4);

        boolean fullSetEffect = false;

        // We don't want armor stands to do the idle animation
        if (!(relatedObject.entity() instanceof ArmorStand)) {
            for (EquipmentSlot slot : EquipmentSlot.values()) {
                if (slot.getType() == EquipmentSlot.Type.HUMANOID_ARMOR)
                    wornArmor.add(relatedObject.entity().getItemBySlot(slot).getItem());
            }

            fullSetEffect = wornArmor.containsAll(ObjectArrayList.of(
                    ItemRegistry.EXAMPLE_ARMOR_BOOTS.get(),
                    ItemRegistry.EXAMPLE_ARMOR_LEGGINGS.get(),
                    ItemRegistry.EXAMPLE_ARMOR_CHESTPLATE.get(),
                    ItemRegistry.EXAMPLE_ARMOR_HELMET.get()));
        }

        renderState.addGeckolibData(ExampleArmorItem.HAS_FULL_SET_EFFECT, fullSetEffect);
    }
}
```

## Registering the Renderer
To register your GeckoLib armor renderer, we need to set up our custom geo render provider for our class.
This render provider allows for dynamic handling of the renderer and its associated details, providing a very powerful access point for custom rendering.

To do this, override `createGeoRenderer` in your item class, providing the consumer a new instance of `GeoRenderProvider`. Then inside that, override `getGeoArmorRenderer` and cache-return your armor renderer instance.

```java
    @Override
    public void createGeoRenderer(Consumer<GeoRenderProvider> consumer) {
        consumer.accept(new GeoRenderProvider() {
            private ExampleArmorRenderer<?> renderer;

            @Nullable
            @Override
            public <S extends HumanoidRenderState> ExampleArmorRenderer<?> getGeoArmorRenderer(@Nullable S renderState, ItemStack itemStack, EquipmentSlot equipmentSlot,
                                                                                              EquipmentClientInfo.LayerType type, @Nullable HumanoidModel<S> original) {
                // Important that we do this. If we just instantiate it directly in the field it can cause incompatibilities with some mods.
                if(this.renderer == null)
                    this.renderer = new ExampleArmorRenderer<>();

                return this.renderer;
            }
        });
    }
```

# Common Issues
## I get an error saying `BipedEntityModel not found`
You likely have a Fabric development environment that utilises split sources - where your client code is specifically separated from the rest of your code. Your GeoArmorRenderer and its associated code need to be in your client sources, not common.