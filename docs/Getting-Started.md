# Getting Started
## Pre-word
GeckoLib, and by extension this wiki, expects you have pre-existing understandings of the following:
1. Basic java concepts and fundamentals
2. General Minecraft concepts
3. Modding with Minecraft in Forge or Fabric

If you do not have these three covered, you'll need to pick them up through some [modding tutorials](https://wiki.mcjty.eu/modding/index.php?title=YouTube-Tutorials) first

## Making a GeckoLib model in Blockbench
### Full videos
<a href="http://www.youtube.com/watch?v=VlUwLXkwb2c"><img src="http://img.youtube.com/vi/VlUwLXkwb2c/0.jpg" width="240"></a>
<a href="http://www.youtube.com/watch?v=lR4Mhd90Wj4"><img src="http://img.youtube.com/vi/lR4Mhd90Wj4/0.jpg" width="240"></a>
<a href="http://www.youtube.com/watch?v=3srLEdFTgVI"><img src="http://img.youtube.com/vi/3srLEdFTgVI/0.jpg" width="240"></a>
<a href="http://www.youtube.com/watch?v=95ds1eltUwU"><img src="http://img.youtube.com/vi/95ds1eltUwU/0.jpg" width="240"></a>

### Creating the Model
To create a new GeckoLib Model, go to `File` -> `New` -> `GeckoLib Animated Model`

To choose your model type, go to `File` -> `GeckoLib Model Settings` and select your object type.

### Converting an existing model
If you have already created a bedrock or java model, you can convert it to the GeckoLib format by going to `File` -> `Convert Project` -> Select `Geckolib Animated Model` Unfortunately, there is no good way to convert a .java file into the GeckoLib format since .java models are not lossless and are very tricky to import. In the future, make sure to save your `.bbmodel` project files.

### Rigging
Preparing a model for animation is known as "rigging". You can think of it as the process of creating a skeleton for your model. Spending a little time rigging makes the animation process much more manageable.

### Grouping
Models consist of cubes and groups. Only groups can be animated, so place all your cubes in groups.

<details>
<summary>Click to show</summary>

![!](https://user-images.githubusercontent.com/110764/88623282-7b72a880-d059-11ea-9754-954428b481ab.png)

</details>


### Parenting and Pivots
The rig for a model is like a skeleton. Groups are the bones, pivots are the joints, and cubes are the flesh.
<details>
  <summary>MasterianoX Tip!</summary>

![009-Parenting](https://user-images.githubusercontent.com/110764/88625203-22a50f00-d05d-11ea-9324-27bc82905482.png)

These images are from the article [Minecraft Modeling & Texturing Tips by MasterianoX](https://web.archive.org/web/20210419144859/https://www.blockbench.net/2019/10/02/minecraft-modeling-texturing-tips/). You can read it for more detail and lots more helpful modeling tips.
  
</details>
    
Unless your model has multiple object parts that can move independently (like if your entity was a school of fish), you probably want a single root group with many nested child groups. When each group moves, it also carries its children.

Pivot points can be set using the pivot tool and affect what point a group pivots from when it rotates.
<details>
  <summary>MasterianoX Tip!</summary>

![016-Pivot-Points](https://user-images.githubusercontent.com/110764/88625350-6f88e580-d05d-11ea-8eb2-8cfdff740a88.png)

These images are from the article [Minecraft Modeling & Texturing Tips by MasterianoX](https://blockbench.net/2019/10/02/minecraft-modeling-texturing-tips/). You can read it for more detail and lots more helpful modeling tips.

</details>

For a basic visual demonstration of pivot points and parenting, see [this video](https://eliot.s3.amazonaws.com/media/games/minecraft/blockbench/rigging.mov) 


## Animating a model in Blockbench
You can animate your model in the Animation tab on the right. 

Animating in GeckoLib is almost the same as animating a bedrock entity, so most bedrock animation tutorials also apply to GeckoLib.

### Working with easing curves
GeckoLib 2.0 added a powerful new feature called easing curves. These allow you to create smooth, natural-looking animations with less effort.

In Bedrock and GeckoLib 1.0, the only type of "tweening" or interpolation that could be used between keyframes was a linear interpolation, or "lerp". This means that as time progresses forwards, the value would change from the starting keyframe to the next keyframe at a constant speed. Real objects don't usually move this way; they need to accelerate a bit when starting and decelerate when stopping.

An easing curve is a mathematical function that allows animations to be gradually interpolated. The value of the "tween" at any given time is taken from the given easing curve rather than a straight line. This allows you to achieve effects like a smooth start quickly and stop, an object overshooting its destination and sliding back into place (back curve), or an object bouncing (bounce curve).

<details>
  <summary>Easing Curve Demo Tip!</summary>

![Easing Curves Animated Diagram](https://64.media.tumblr.com/5944bcf4f7fe9c0c99f7a593f233731a/tumblr_mj7bx09MDo1s5nl47o2_r1_500.gifv)

Source: [1ucasvb](https://1ucasvb.tumblr.com/post/44666043888/easing-functions-are-an-immensely-useful-tool-for). Note some curve names differ from ours, but the principles are the same.

</details>

In addition, there are three directions in a curve that can be applied. "In" usually means the curve is applied, focusing on the beginning of the interpolation and a smooth-looking start. "Out" usually means the curve is used focusing on the end of the interpolation (the reverse of "In"), focusing on a smooth-looking end. "InOut" means the curve is symmetrically applied to both the start and end. In the animation above, when the animation plays from left to right, it corresponds to "In", and when it plays backward/right to the left, it corresponds to "Out". See below for a comparison:

<details>
<summary>Click to show</summary>

![easing-directions](https://user-images.githubusercontent.com/110764/87970177-38706e00-ca78-11ea-8091-aa532e8c15ad.gif)

</details>

_Source: [Prototypr](https://prototypr.io/news/animation-easing-functions-explained/)_

We implemented all of the easing curves from [easings.net](https://easings.net/) and recommended you check out that website for an interactive, animated explanation of all the different curves and directions.

We also added a default "linear" curve to emulate bedrock behavior and a "step" curve which snaps the value to a specified number of steps instead of moving smoothly. This can be used to animate things like clock hands or simulate a reduced framerate.

<details>
  <summary>Step Curve Demo</summary>

![step-demo](https://user-images.githubusercontent.com/110764/87971479-43c49900-ca7a-11ea-9369-35acc5c350bf.gif)

</details>

In addition, we created arguments for the "back", "elastic", and "bounce" curves to give you additional control over their shapes.

In GeckoLib, we use the right-hand or "to" keyframe to specify the easing for each tween. Therefore, there is no easing curve on the first keyframe in any timeline. You must make a second keyframe **to assign an easing curve**.

Eliot also made [a code sandbox to explore the different curves](https://editor.p5js.org/fadookie/present/rUp_FBuLn) and saw the effect of the adjustment parameters for ones that have them. Feel free to play around with it if you find it helpful.

Here's a short demo of how to use the easing curves editor:
<details>
<summary>Click to show</summary>

![easing-tutorial1](https://user-images.githubusercontent.com/110764/87967505-c39b3500-ca73-11ea-910c-65d72c772ccb.gif)

</details>

## Exporting the model
After making your model in Blockbench, you must export several things.

1. The actual model (`File` -> `Export` -> `GeckoLib Model`)
2. The texture (Right-click the texture in the `Textures` panel and `Save As`)
3. Optionally, the item display settings if you're in the Item mode. (`File` -> `Export` -> `GeckoLib Display Settings`)