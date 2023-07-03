GeckoLib supports custom callbacks from animations via keyframe handlers. This allows for your animation to define certain additional effects such as particles, sounds, or just about anything else.

To use this feature in BlockBench, click `Animation` -> `Animate Effects`. You'll see a new animation panel pop up in the animator. From here, you can add global keyframes to your model.

This is split into three types in GeckoLib:
* Sounds
* Particles
* Custom Instructions

# Sound Keyframes
To handle sound keyframe callbacks, you add an instance of [ISoundListener](https://github.com/Tslat/geckolib/blob/1.19/Forge/core/src/main/java/software/bernie/geckolib3/core/controller/AnimationController.java#L133) to your `AnimationController` via `registerSoundListener`.
This listener will then be called at the appropriate time as marked by the keyframe in the animation json.
For an example of this, see the [Jack in the Box](https://github.com/bernie-g/geckolib/blob/1.19/Forge/src/main/java/software/bernie/example/item/JackInTheBoxItem.java#L71) example item

# Particle Keyframes 
GeckoLib doesn't do any extra work for particles. However, you can still subscribe to the particle listener and do your particle rendering if you'd like. This process is precisely the same as for sound keyframes. (If you use this feature and do something cool with it, I'd love to see it in action). 

# Custom Instruction Keyframes
Custom instructions are helpful for non-sound and non-particle things you want to do to your entity at a specific time in your keyframe. This can be anything, from rendering a hat to sending a chat message. You can see an example of a sound listener in [the Example Bat Entity.](https://github.com/bernie-g/geckolib/blob/1.18/Forge/src/main/java/software/bernie/example/entity/GeoExampleEntity.java#L57)
