# Steps
Creating a GeckoLib entity requires the following steps:
1. [Creating your Blockbench Model](https://github.com/bernie-g/geckolib/wiki/Making-Your-Models-(Blockbench))
2. [Creating your Geo Model](https://github.com/bernie-g/geckolib/wiki/Geo-Models-(Geckolib3))
3. Creating your entity class
4. Creating and registering your renderer

Steps #1 and #2 will not be covered on this page, instead visit their respective links for info.
This page will focus on steps #3 and #4

# Full Video Guides
<details>
<summary>Forge</summary>

<a herf="https://youtube.com/watch?v=62GMA9Yg938"><img src="http://img.youtube.com/vi/62GMA9Yg938/0.jpg" width="220"></a>
<a href="http://www.youtube.com/watch?v=-TrAz-zJsh8"><img src="http://img.youtube.com/vi/-TrAz-zJsh8/0.jpg" width="220"></a>

</details>
<details>
<summary>Fabric</summary>

<a herf="https://youtube.com/watch?v=JYPZdblz1C4"><img src="http://img.youtube.com/vi/JYPZdblz1C4/0.jpg" width="220"></a>
<a href="http://www.youtube.com/watch?v=KXDXnkv7ZFM"><img src="http://img.youtube.com/vi/KXDXnkv7ZFM/0.jpg" width="220"></a>

</details>



# Entity Animations
In order to create an entity with GeckoLib you need to do several things.

1. Create the Entity class (extends `LivingEntity` or any subtype)
2. Create the Renderer class (extends `GeoEntityRenderer`)
3. Create the [Model](models.md) class (extends `AnimatedGeoModel`)

**This wiki almost exclusively uses Mojmapping/Yarn mappings. If you need to figure out the yarn name for a Mojmapping class/field/method, check out the [`fabric`](https://github.com/bernie-g/geckolib/tree/fabric/1.16) branch of geckolib or use the linkie bot in the GeckoLib [discord](https://discord.com/invite/MNQcKxB).**
    
## Entity Class
Any GeckoLib object has to extend [`IAnimatable`](https://github.com/bernie-g/geckolib-core/blob/master/src/main/java/software/bernie/geckolib3/core/IAnimatable.java). This exposes two methods you need to override:

- `getFactory()` - All you need to here is return a member field of type `AnimationFactory`. This needs to be passed in an instance of your entity (usually done by passing in `this`)
- `registerControllers` - This method is called everytime a new instance of your animatable object (in this case your entity) is created. So, you should create your animation controllers, register listeners, and do any initial setup here. Take a look at the example below for a more obvious example. Although not recommended, you can store a reference to any animation controllers created in this method **only for entities**.

### Entity Class Example

**Forge 1.18.2/1.19.2**

```java
public class GeoExampleEntity extends PathfinderMob implements IAnimatable {
        private AnimationFactory factory = GeckoLibUtil.createFactory(this);
    
        public GeoExampleEntity(EntityType<? extends PathfinderMob> type, Level worldIn) {
            super(type, worldIn);
            this.noCulling = true;
        }
        
        private <E extends IAnimatable> PlayState predicate(AnimationEvent<E> event) {
            event.getController().setAnimation(new AnimationBuilder().addAnimation("animation.bat.fly", EDefaultLoopTypes.LOOP));
            return PlayState.CONTINUE;
        }
    
        @Override
        public void registerControllers(AnimationData data) {
            data.addAnimationController(new AnimationController<GeoExampleEntity>(this, "controller", 0, this::predicate));
        }
    
        @Override
        public AnimationFactory getFactory() {
            return this.factory;
        }
}
```

**Fabric 1.18.2/1.19.2**

```java
public class GeoExampleEntity extends PathAwareEntity implements IAnimatable {
        private AnimationFactory factory = GeckoLibUtil.createFactory(this);
    
        public GeoExampleEntity(EntityType<? extends PathAwareEntity> type, World worldIn) {
            super(type, worldIn);
            this.ignoreCameraFrustum = true;
        }
    
        private <E extends IAnimatable> PlayState predicate(AnimationEvent<E> event) {
            event.getController().setAnimation(new AnimationBuilder().addAnimation("animation.bat.fly", EDefaultLoopTypes.LOOP));
            return PlayState.CONTINUE;
        }
    
        @Override
        public void registerControllers(AnimationData data) {
            data.addAnimationController(new AnimationController<GeoExampleEntity>(this, "controller", 0, this::predicate));
        }
    
        @Override
        public AnimationFactory getFactory() {
            return this.factory;
        }
}
```
    
### Registering the Entity
To register the entity, use [Deferred Registries](https://mcforge.readthedocs.io/en/latest/concepts/registries/#deferredregister) for Forge and for Fabric see [HERE](https://fabricmc.net/wiki/tutorial:entity).


## Renderer
Entity renderers are fairly simple. All you need to do is create a renderer class that extends `GeoEntityRenderer`, like this:

**Forge 1.18.2/1.19.2**

```java
    public class ExampleGeoRenderer extends GeoEntityRenderer<GeoExampleEntity> {
        public ExampleGeoRenderer(EntityRendererProvider.Context renderManager) {
            super(renderManager, new ExampleEntityModel());
        }
    }
```

**Fabric 1.18.2/1.19.2**

```java
    public class ExampleGeoRenderer extends GeoEntityRenderer<GeoExampleEntity> {
    	public ExampleGeoRenderer(EntityRendererFactory.Context renderManager) {
    		super(renderManager, new ExampleEntityModel());
    	}
    }
```

Make sure to pass in the correct [model](models.md) class into the super constructor.

### Registering the Renderer
If you don't register the renderer, your game will crash (in 1.15+) or show as a white box (in 1.12). 
To register your renderer, place this method call in your `EntityRenderersEvent.RegisterRenderers` event handler (or `onInitializeClient` in Fabric):

**Forge  1.18.2/1.19.2**

```java
    @SubscribeEvent
    public static void registerRenderers(final EntityRenderersEvent.RegisterRenderers event) {
        event.registerEntityRenderer(EntityRegistry.GEO_EXAMPLE_ENTITY.get(), ExampleGeoRenderer::new);
    }
```

**Fabric 1.18.2/1.19.2**

```java
    @Override
    public void onInitializeClient() {
        EntityRendererRegistry.register(EntityRegistry.GEO_EXAMPLE_ENTITY, ExampleGeoRenderer::new);
    }
```

## Model
Entity models in GeckoLib are the same as models for any other animation type. See the article on [models](https://github.com/bernie-g/geckolib/wiki/Models).
