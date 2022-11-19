# Upgrading from GeckoLib 3.1.x to 4.0

GeckoLib 4.0 was a substantial overhaul of the entire library and all of its associated classes.
Because of this, there will be some things you will need to change in your mod to update your mod to work with GeckoLib 4.0+

## Change Summary
Due to the extent of the overhaul in 4.0, there's not really any point in listing out all changes.
Instead we can give a quick summary of the things that are most likely to impact you as a mod dev.

The below list is **not** an exhaustive list of changes, these are just the ones that are likely to be the most important ones

### Class Renames
* `AnimationData` -> `AnimatableManager`
* `IGeoRenderer` -> `GeoRenderer`
* `GeoLayerRenderer` -> `GeoRenderLayer`
* `LayerGlowingAreasGeo` -> `AutoGlowingGeoLayer`
* `AnimatedGeoModel` -> `GeoModel`
* `GeckoLibIdTracker` -> `AnimatableIdCache`
* `AnimationBuilder` -> `RawAnimation`
* `IAnimatable` -> `GeoAnimatable`
* `IBone` -> `CoreGeoBone`
* `ILoopType` -> `Animation$LoopType`

### Class Merges/Removals
* `AbstractLayerGeo` -> Merged into `GeoRenderLayer`
* `IAnimatableModelProvider` -> Removed, functionality moved into renderers
* `GeoModelProvider` -> Removed, functionality moved into renderers
* `AnimatedTickingGeoModel` -> Removed, functionality moved into renderers
* `EasingManager` -> Merged into `EasingType`
* `EasingFunctionArgs` -> Merged into `EasingType`
* `IAnimationTickable` -> Removed, functionality moved into renderers
* `IAnimatableModel` -> Merged into `GeoModel`
* `EDefaultLoopTypes` -> Merged into `Animation$LoopType`

## Creating your `Animatable` class
Previously in GeckoLib3, you would implement `IAnimatable`. In GeckoLib4, there are a handful of specific interfaces that you select from depending on your animatable type.
These are important because they hold useful builtin methods that will likely be critical for your interaction with GeckoLib

| Animatable Type  | Interface |
| ------------- | ------------- |
| Entity | `GeoEntity` |
| Projectile | `GeoEntity` |
| BlockEntity | `GeoBlockEntity` |
| Item | `GeoItem` |
| Armor | `GeoItem` |
| Existing Entity | `GeoReplacedEntity` |

## Creating your `AnimationFactory`
With exception to the very newest of the GeckoLib3 versions, you previously instantiated your `AnimationFactory` with its constructor. In GeckoLib4, you instantiate your factory with `GeckoLibUtil.createFactory(Animatable)`.
This allows GeckoLib to create a factory of an appropriate type for your animatable

## Example Entity in GeckoLib4
```java
public class ExampleEntity extends PathfinderMob implements GeoEntity {
    private final AnimationFactory factory = GeckoLibUtil.createFactory(this);

    public ExampleEntity (EntityType<? extends ExampleEntity> type, Level level) {
        super(type, level);
    }

    // Add a generic idle controller, with a 5-tick transition time
	@Override
    public void registerControllers(AnimatableManager<?> manager) {
        manager.addController(new AnimationController<>(this, "idle", 5, event -> {
            event.getController().setAnimation(DefaultAnimations.IDLE);

            return PlayState.CONTINUE;
        }));
    }

    @Override
    public AnimationFactory getFactory() {
        return this.factory;
    }
}
```