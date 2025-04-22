Another animation-handling feature of GeckoLib is one-off triggered animations. This opens a lot of interesting options for more complex objects and animations.
Triggered animations will override the `AnimationTest` calls for the `AnimationController` that is running it for the duration that it is being run, so it is recommended that you only trigger non-looping animations, but it can still be stopped by calling `stop()` on the controller at any stage.

You can additionally let your `AnimationTest` handle triggered animations by calling `#receiveTriggeredAnimations` on your AnimationController, but this can get messy quickly, so don't do this unless you know what you're doing

# Use Cases
There are a few common use-cases for triggered animations, in case you're having trouble figuring out how to best utilise them

### One-off Animations
You might use triggered animations for an animation that you just want to play once, now. For example, a gun's firing animation,
or a monster roaring.\
Using triggered animations for this means you don't have to keep track of the animatable's state, you can just tell it to play the animation and be done.

### Animation Transitions
This is a common use-case that people forget about.\
When you are transitioning from one animation state to another (E.G. walking to sitting down), you might want an animation that does the sitting down and standing up
transition.

This can get very ugly with trying to keep track of the various states of the transition in variables.\
Instead, we can have the controller just handle the walking and sitting, depending on which the animatable should be doing,
and when we want to switch between the two, we can use a triggered animation for 'standing up', or 'sitting down', which will automatically disguise the swap for us, in a nice visual manner.

# Usage
### Registration
To use this system, we must first tell our controller that they have a triggerable animation. This is done by calling `.triggerableAnim` on the controller when we instantiate it, giving it a trigger name, and the `RawAnimation` associated with the trigger

E.G.
```java
public void registerControllers(AnimatableManager.ControllerRegistrar controllers) {
    controllers.add(new AnimationController<>(this, "shoot_controller", animTest -> PlayState.STOP)
        .triggerableAnim("shoot", SHOOT_ANIM));
}
```

> [!NOTE]
> For singleton animatables (Items and replaced geo entities), you must additionally register your syncable animatable with GeckoLib in your class constructor via `SingletonGeoAnimatable.registerSyncedAnimatable`

E.G.
```java
public ExampleItem(Properties properties) {
    super(properties);

    SingletonGeoAnimatable.registerSyncedAnimatable(this);
}
```

### Triggering
#### Non-Armor
Once that has been done, we can then call `triggerAnim` from the server side at any time, providing the controller name and the trigger name.

E.G.
```java
public InteractionResult use(Level level, Player player, InteractionHand hand) {
    if (level instanceof ServerLevel serverLevel)
        triggerAnim(player, GeoItem.getOrAssignId(player.getItemInHand(hand), serverLevel), "shoot_controller", "shoot");

    return super.use(level, player, hand);
}
```

> [!TIP]
> You can stop a triggered animation prematurely by calling `#stopTriggeredAnim`

#### Armor
Because GeckoLib armor is still technically an item, there's a separate method for handling worn-armor triggered animations.

This is done in the exact same way as non-armor, however we use `#triggerArmorAnim` instead

E.G.
```java
public InteractionResult use(Level level, Player player, InteractionHand hand) {
    if (level instanceof ServerLevel serverLevel)
        triggerArmorAnim(player, GeoItem.getOrAssignId(player.getItemBySlot(EquipmentSlot.HEAD), serverLevel), "motion_controller", "open_helmet");

    return super.use(level, player, hand);
}
```

> [!TIP]
> You can stop a triggered armor animation prematurely by calling `#stopTriggeredArmorAnim`