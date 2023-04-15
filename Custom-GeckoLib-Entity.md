**This wiki page assumes you are in the `Entity` setting in your GeckoLib blockbench model. Learn how to change this [here](https://github.com/bernie-g/geckolib/wiki/Getting-Started#creating-a-model)**

## Video Guides
<a href="http://www.youtube.com/watch?v=-TrAz-zJsh8"><img src="http://img.youtube.com/vi/-TrAz-zJsh8/0.jpg" width="240"></a>
<a href="http://www.youtube.com/watch?v=KXDXnkv7ZFM"><img src="http://img.youtube.com/vi/KXDXnkv7ZFM/0.jpg" width="240"></a>

<a herf="https://youtube.com/watch?v=62GMA9Yg938"><img src="http://img.youtube.com/vi/62GMA9Yg938/0.jpg" width="240"></a>
<a herf="https://youtube.com/watch?v=JYPZdblz1C4"><img src="http://img.youtube.com/vi/JYPZdblz1C4/0.jpg" width="240"></a>

# Entity Animations
In order to create an entity with GeckoLib you need to do several things.

1. Create the Entity class (extends `LivingEntity` or any subtype)
2. Create the Renderer class (extends `GeoEntityRenderer`)
3. Create the [Model](models.md) class (extends `GeoModel`)

**This wiki almost exclusively uses Mojmap mappings. If you need to figure out the yarn name for a Mojmap class/field/method, check out the [`fabric`](https://github.com/bernie-g/geckolib/tree/main/Fabric) branch of GeckoLib or use the linkie bot in the GeckoLib [discord](https://discord.gg/Bt3p6kA6TK).**
    
## Entity Class
Any GeckoLib object has to extend [`GeoAnimatable`](https://github.com/bernie-g/geckolib/blob/main/Forge/core/src/main/java/software/bernie/geckolib/core/animatable/GeoAnimatable.java). This exposes two methods you need to override:

- `getAnimatableInstanceCache()` - All you need to here is return a member field of type `AnimatableInstanceCache`. This needs to be passed in an instance of your entity (usually done by passing in `this`)
- `registerControllers` - This method is called every time a new instance of your animatable object (in this case your entity) is created. So, you should create your animation controllers, register listeners, and do any initial setup here. Take a look at the example below for a more obvious example.

### Entity Class Example
```java
public class ExampleEntity extends PathfinderMob implements GeoEntity {
    private final AnimatableInstanceCache cache = GeckoLibUtil.createInstanceCache(this);

    public ExampleEntity(EntityType<? extends ExampleEntity> type, Level level) {
        super(type, level);
    }

	@Override
    public void registerControllers(AnimatableManager.ControllerRegistrar controllers) {
        controllers.add(new AnimationController<>(this, "idle", 5, state -> state.setAndContinue(DefaultAnimations.IDLE)));
    }

    @Override
    public AnimatableInstanceCache getAnimatableInstanceCache() {
        return this.cache;
    }
}
```
    
### Registering the Entity
To register the entity, use [Deferred Registries](https://mcforge.readthedocs.io/en/latest/concepts/registries/#deferredregister) for Forge and for Fabric see [HERE](https://fabricmc.net/wiki/tutorial:entity).

## Renderer
Entity renderers are fairly simple. All you need to do is create a renderer class that extends `GeoEntityRenderer`, like this:

```java
    public class ExampleGeoRenderer extends GeoEntityRenderer<GeoExampleEntity> {
        public ExampleGeoRenderer(EntityRendererProvider.Context renderManager) {
            super(renderManager, new ExampleEntityModel());
        }
    }
```

Make sure to pass in the correct [model](models.md) class into the super constructor.

### Registering the Renderer
If you don't register the renderer, your game will crash.
To register your renderer, place this method call in your `EntityRenderersEvent.RegisterRenderers` event handler (or `onInitializeClient` in Fabric):

**Forge**
```java
    @SubscribeEvent
    public static void registerRenderers(final EntityRenderersEvent.RegisterRenderers event) {
        event.registerEntityRenderer(EntityRegistry.EXAMPLE_ENTITY.get(), ExampleGeoRenderer::new);
    }
```

**Fabric**
```java
    @Override
    public void onInitializeClient() {
        EntityRendererRegistry.register(EntityRegistry.EXAMPLE_ENTITY, ExampleGeoRenderer::new);
    }
```

## Model
Entity models in GeckoLib are the same as models for any other animation type. See the article on [models](https://github.com/bernie-g/geckolib/wiki/Models).
