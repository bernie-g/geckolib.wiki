# FAQ's
Occasionally you may run into issues with GeckoLib. Before submitting an issue, please read through this page first.

## Animation only plays once

Make sure that you set your animation to loop in BlockBench. You can always use the override of `RawAnimation.begin().then()` that takes an [Animation.LoopType](https://github.com/bernie-g/geckolib/blob/main/Forge/core/src/main/java/software/bernie/geckolib/core/animation/Animation.java#L39-L46) parameter. This will override the loop value set in BlockBench.