The [AnimationController](https://github.com/bernie-g/geckolib/blob/1.21.1/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java) is the class that handles animations for GeckoLib animatables.

Its purpose is to give users an entrypoint to managing animations for an animatable instance, primarily doing so through the use of its [`AnimationStateHandler`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L813).

Each `AnimationController` handles **ONE** animation at a time, and each animatable may have one or more controllers, allowing for multiple simultaneous animations to be played concurrently.

# How it works

# Triggered Animations
AnimationControllers can have zero or more "triggered" animations registered to it. For more information on how to implement and use triggered animations, see the [relevant wiki page](https://github.com/bernie-g/geckolib/wiki/Triggerable-Animations-(Geckolib4))

When a triggered animation is triggered on a controller, the controller will skip the `AnimationState` check entirely while the triggered animation plays. Once the triggered animation finishes, it will clear itself and return to checking the `AnimationState` as normal.
If for some reason you want to manage the `AnimationState` even when a triggered animation is playing, you may do so by marking your controller with [`.receiveTriggeredAnimations()`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L230).

> [!NOTE]
> Enabling `receiveTriggeredAnimations` will cause your controller to be able to interrupt triggered animations, and so your predicate must account for the controller potentially playing a triggered animation. 
> [`AnimationController#isPlayingTriggeredAnimation`](https://github.com/bernie-g/geckolib/blob/b30ed7958f4d4ccb1e74b352dbbb9aa2ca266fb8/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L348) can be used to check this easily.