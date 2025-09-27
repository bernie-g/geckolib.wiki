The [AnimationController](https://github.com/bernie-g/geckolib/blob/1.21.1/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java) is the class that handles animations for GeckoLib animatables.

Its purpose is to give users an entrypoint to managing animations for an animatable instance, primarily doing so through the use of its [`AnimationStateHandler`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L813).

Each `AnimationController` handles **ONE** animation at a time, and each animatable may have one or more controllers, allowing for multiple simultaneous animations to be played concurrently.

# How it works
When you create an Animatable, you will be prompted to add [`registerControllers`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/animatable/GeoAnimatable.java#L35) to your class. This is your space to add as many controllers as you need to add for your animating purposes.

```java
public void registerControllers(AnimatableManager.ControllerRegistrar controllers) {
    // Register your controllers here
}
```

> [!NOTE]
> If your animatable does not have any animations, you do not need to register any controllers.

You can then register a controller to the registrar, setting it up however you want to.

E.G.
```java
public void registerControllers(AnimatableManager.ControllerRegistrar controllers) {
    controllers.add(new AnimationController(this, "Walking", 0, state -> {
        return state.isMoving() ? state.setAndContinue(DefaultAnimations.WALK) : PlayState.STOP;
    }));
}
```

## Controller Settings
You may notice when constructing your `AnimationController`, there are a few parameters to pass in. There are also some additional settings you may set on your controller(s) at any time.

* `name` - This is the name of the `AnimationController`. Each controller in an animatable should have a unique name, ideally related to what the controller's animations are (E.G. "Walking" for a walking-animation controller)
* `transitionTickTime` - This is the number of game ticks that the controller should use to interpolate between two animations (or when starting an animation). This can act to smooth out movement, but may also cause your animation's timing to look off. It's recommended to leave this as default, but feel free to experiment.
* `animationHandler` - This is the predicate that you as a user create to determine what animation(s) the controller should be playing, and when. See the [AnimationStateHandler](#the-animationstatehandler) section for more information.
* [`setSoundKeyframeHandler`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L128) - This is a method that can be added to your controller's registration to register a sound keyframe handler. See the [relevant wiki page](https://github.com/bernie-g/geckolib/wiki/Keyframe-Triggers-(Geckolib4)#sound-keyframes) for more info
* [`setParticleKeyframeHandler`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L139) - This is a method that can be added to your controller's registration to register a particle keyframe handler. See the [relevant wiki page](https://github.com/bernie-g/geckolib/wiki/Keyframe-Triggers-(Geckolib4)#particle-keyframes) for more info
* [`setCustomInstructionKeyframeHandler`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L150) - This is a method that can be added to your controller's registration to register a custom instruction keyframe handler. See the [relevant wiki page](https://github.com/bernie-g/geckolib/wiki/Keyframe-Triggers-(Geckolib4)#custom-instruction-keyframes) for more info
* [`setAnimationSpeed`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L178) - This is a method that can be added to your controller's registration to override how fast the animations it handles run. A value of `2` runs animations twice as fast, etc.
* [`setAnimationSpeedHandler`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L164) - A more customisable version of `setAnimationSpeed`
* [`setOverrideEasingType`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L190) - This is a method that can be added to your controller's registration to force an override of [`EasingType`](https://github.com/bernie-g/geckolib/wiki/Making-Your-Models-(Blockbench)#working-with-easing-curves) for all animations
* [`setOverrideEasingTypeFunction`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L202) - A more customisable version of `setOverrideEasingType`.
* [`receiveTriggeredAnimations`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L230) - This is a method that can be added to your controller's registration to add a triggered animation. See the [Triggered Animations](#triggered-animations) section for more info.

# Triggered Animations
AnimationControllers can have zero or more "triggered" animations registered to it. For more information on how to implement and use triggered animations, see the [relevant wiki page](https://github.com/bernie-g/geckolib/wiki/Triggerable-Animations-(Geckolib4))

When a triggered animation is triggered on a controller, the controller will skip the `AnimationState` check entirely while the triggered animation plays. Once the triggered animation finishes, it will clear itself and return to checking the `AnimationState` as normal.
If for some reason you want to manage the `AnimationState` even when a triggered animation is playing, you may do so by marking your controller with [`.receiveTriggeredAnimations()`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L230).

> [!NOTE]
> Enabling `receiveTriggeredAnimations` will cause your controller to be able to interrupt triggered animations, and so your predicate must account for the controller potentially playing a triggered animation. 
> [`AnimationController#isPlayingTriggeredAnimation`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L348) can be used to check this easily.