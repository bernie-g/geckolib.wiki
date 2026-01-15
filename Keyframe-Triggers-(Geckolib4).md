GeckoLib supports custom callbacks from animations via keyframe handlers. This allows for your animation to define certain additional effects such as particles, sounds, or just about anything else.

To use this feature in BlockBench, click `Animation` -> `Animate Effects`. You'll see a new animation panel pop up in the animator. From here, you can add global keyframes to your model.

This is split into three types in GeckoLib:
* Sounds
* Particles
* Custom Instructions

# Sound Keyframes
To handle sound keyframe callbacks, you add an instance of [SoundKeyframeHandler](https://github.com/bernie-g/geckolib/blob/857f66694c4fe9e5f7ff0032e7cd1547926940c4/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L797) to your `AnimationController` via `setSoundKeyframeHandler`.
This listener will then be called at the appropriate time as marked by the keyframe in the animation json.
For an example of this, see the [Jack in the Box](https://github.com/bernie-g/geckolib-examples/blob/a5ba89653632322c0acba20b3d75895bd11dae13/common/src/main/java/com/example/examplemod/item/JackInTheBoxItem.java#L66) example item

## AutoPlayingSoundKeyframeHandler
GeckoLib has a builtin `SoundKeyframeHandler` that allows you to skip the boilerplate of handling basic sound playing yourself.

To use this, add a SoundKeyframeHandler like normal, but instead of your own, just pass a new instance of [AutoPlayingSoundKeyframeHandler](https://github.com/bernie-g/geckolib/blob/1.21.1/common/src/main/java/software/bernie/geckolib/animation/keyframe/event/builtin/AutoPlayingSoundKeyframeHandler.java)

Then, in your animation json, you can use either of the two below formats for your keyframe instructions to have the handler auto-handle the sound for you:

`namespace:soundid`<br>
`namespace:soundid|volume|pitch`

# Particle Keyframes 
To handle particle keyframe callbacks, you add an instance of [ParticleKeyframeHandler](https://github.com/bernie-g/geckolib/blob/857f66694c4fe9e5f7ff0032e7cd1547926940c4/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L808) to your `AnimationController` via `setParticleKeyframeHandler`.
This listener will then be called at the appropriate time as marked by the keyframe in the animation json.

# Custom Instruction Keyframes
Custom instructions are helpful for non-sound and non-particle things you want to do to your entity at a specific time in your keyframe.
To handle custom keyframe callbacks, you add an instance of [ICustomInstructionListener](https://github.com/bernie-g/geckolib/blob/857f66694c4fe9e5f7ff0032e7cd1547926940c4/common/src/main/java/software/bernie/geckolib/animation/AnimationController.java#L819) to your `AnimationController` via `setCustomInstructionKeyframeHandler`.
This listener will then be called at the appropriate time as marked by the keyframe in the animation json.