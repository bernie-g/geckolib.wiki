GeckoLib supports custom callbacks from animations via keyframe handlers. This allows for your animation to define certain additional effects such as particles, sounds, or just about anything else.

To use this feature in BlockBench, click `Animation` -> `Animate Effects`. You'll see a new animation panel pop up in the animator. From here, you can add global keyframes to your model.

This is split into three types in GeckoLib:
* Sounds
* Particles
* Custom Instructions

# Sound Keyframes
To handle sound keyframe callbacks, you add an instance of [KeyframeEventHandler](https://github.com/bernie-g/geckolib/blob/999a39c6e9f9b70e8b52ba3aae6097f45e8125f0/common/src/main/java/software/bernie/geckolib/animatable/processing/AnimationController.java#L888) to your `AnimationController` via `setSoundKeyframeHandler`.
This listener will then be called at the appropriate time as marked by the keyframe in the animation json.

For an example of this, see the [Jack in the Box](https://github.com/bernie-g/geckolib-examples/blob/00bad9fd84788daf15e282948b9fbb353a174dbb/common/src/main/java/com/example/examplemod/item/JackInTheBoxItem.java#L65) example item

## AutoPlayingSoundKeyframeHandler
GeckoLib has a builtin `SoundKeyframeHandler` that allows you to skip the boilerplate of handling basic sound playing yourself.

To use this, add a SoundKeyframeHandler like normal, but instead of your own, just pass a new instance of [AutoPlayingSoundKeyframeHandler](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/animation/keyframe/event/handler/AutoPlayingSoundKeyframeHandler.java)

Then, in your animation json, you can use either of the two below formats for your keyframe instructions to have the handler auto-handle the sound for you:

`namespace:soundid`<br>
`namespace:soundid|volume|pitch`

# Particle Keyframes
To handle particle keyframe callbacks, you add an instance of `KeyframeEventHandler` to your `AnimationController` via `setParticleKeyframeHandler`.
This listener will then be called at the appropriate time as marked by the keyframe in the animation json.

# Custom Instruction Keyframes
Custom instructions are helpful for non-sound and non-particle things you want to do to your entity at a specific time in your keyframe.
To handle custom keyframe callbacks, you add an instance of `KeyframeEventHandler` to your `AnimationController` via `setCustomInstructionKeyframeHandler`.
This listener will then be called at the appropriate time as marked by the keyframe in the animation json.