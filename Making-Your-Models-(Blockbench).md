GeckoLib utilises a custom plugin in [Blockbench](https://www.blockbench.net/)

This page and by extension this wiki assumes you are utilising Blockbench to create your model and animation jsons

# Table of Contents
- [Installing the Plugin](#installing-the-plugin)
- [Full Video Tutorials](#full-video-tutorials)
- [Creating a New Model](#creating-a-new-model)
- [Converting an Existing Model](#converting-an-existing-model)
- [Rigging](#rigging)
  - [Grouping](#grouping)
  - [Parenting and Pivots](#parenting-and-pivots)
- [Animating a Model in Blockbench](#animating-a-model-in-blockbench)
  - [Molang](#molang)
  - [Working With Easing Curves](#working-with-easing-curves)
  - [Exporting the Model](#exporting-the-model)
- [Common Issues](#common-issues)
  - [I can't find the Geckolib Animated Model project type](#i-cant-find-the-geckolib-animated-model-project-type)

# Installing the Plugin
To make GeckoLib models and animations in Blockbench, you must first install the GeckoLib plugin for Blockbench.

To do this, follow these steps:

1. Start Blockbench and open the file `File` menu in the top left corner.
2. Select `Plugins...` to open the built-in plugin browser.
3. Make sure you are in the `Available` tab, then search for the plugin. Ex: `GeckoLib Animation Utils`
4. Once you have found it, press the `Install` button on the right-hand side.

# Full Video Tutorials
<a href="http://www.youtube.com/watch?v=VlUwLXkwb2c"><img src="http://img.youtube.com/vi/VlUwLXkwb2c/0.jpg" width="220"></a>
<a href="http://www.youtube.com/watch?v=lR4Mhd90Wj4"><img src="http://img.youtube.com/vi/lR4Mhd90Wj4/0.jpg" width="220"></a>
<a href="http://www.youtube.com/watch?v=3srLEdFTgVI"><img src="http://img.youtube.com/vi/3srLEdFTgVI/0.jpg" width="220"></a>
<a href="http://www.youtube.com/watch?v=95ds1eltUwU"><img src="http://img.youtube.com/vi/95ds1eltUwU/0.jpg" width="220"></a>

# Creating a New Model
To create a new GeckoLib Model, go to `File` -> `New` -> `GeckoLib Animated Model`

To choose your model type, go to `File` -> `GeckoLib Model Settings` and select your object type.

# Converting an Existing Model
If you have already created a bedrock or modded entity model, you can convert it to the GeckoLib format by going to `File` -> `Convert Project` -> Select `Geckolib Animated Model` 
Unfortunately, there is no good way to convert a .java file directly into a GeckoLib model - make sure you save your .bbmodel project files so you always have them!

# Rigging
Preparing a model for animation is known as "rigging". You can think of it as the process of creating a skeleton for your model. Spending a little time rigging makes the animation process much more manageable.

## Grouping
Models consist of cubes and groups. Only groups can be animated, so place all your cubes in groups.

<details>
<summary>Click to show</summary>

![!](https://user-images.githubusercontent.com/110764/88623282-7b72a880-d059-11ea-9754-954428b481ab.png)

</details>


## Parenting and Pivots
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

# Animating a Model in Blockbench
You can animate your model in the Animation tab on the right. 

Animating in GeckoLib is almost the same as animating a bedrock entity, so most bedrock animation tutorials also apply to GeckoLib.

## Molang
GeckoLib supports a expression-based math system for advanced animations, such as sine-functions.
For more information on this, see the [Molang Page](https://github.com/bernie-g/geckolib/wiki/Molang)

## Working with easing curves
GeckoLib 2.0 added a powerful new feature called easing curves. These allow you to create smooth, natural-looking animations with less effort.

In Bedrock and GeckoLib 1.0, the only type of "tweening" or interpolation that could be used between keyframes was a linear interpolation, or "lerp". This means that as time progresses forwards, the value would change from the starting keyframe to the next keyframe at a constant speed. Real objects don't usually move this way; they need to accelerate a bit when starting and decelerate when stopping.

An easing curve is a mathematical function that allows animations to be gradually interpolated. The value of the "tween" at any given time is taken from the given easing curve rather than a straight line. This allows you to achieve effects like a smooth start quickly and stop, an object overshooting its destination and sliding back into place (back curve), or an object bouncing (bounce curve).

Information on easing types and their construction can be found [here](https://easings.net/#)

<details>
  <summary>Easing curves visualised</summary>

![Easing Curves Animated Diagram](https://64.media.tumblr.com/5944bcf4f7fe9c0c99f7a593f233731a/tumblr_mj7bx09MDo1s5nl47o2_r1_500.gifv)

Source: [1ucasvb](https://1ucasvb.tumblr.com/post/44666043888/easing-functions-are-an-immensely-useful-tool-for). Note some curve names differ from ours, but the principles are the same.

</details>

In addition, there are three directions in a curve that can be applied. "In" usually means the curve is applied, focusing on the beginning of the interpolation and a smooth-looking start. "Out" usually means the curve is used focusing on the end of the interpolation (the reverse of "In"), focusing on a smooth-looking end. "InOut" means the curve is symmetrically applied to both the start and end. In the animation above, when the animation plays from left to right, it corresponds to "In", and when it plays backward/right to the left, it corresponds to "Out". See below for a comparison:

<details>
<summary>Ease in vs ease out</summary>

![easing-directions](https://user-images.githubusercontent.com/110764/87970177-38706e00-ca78-11ea-8091-aa532e8c15ad.gif)

_Source: [Prototypr](https://prototypr.io/news/animation-easing-functions-explained/)_
</details>

Here's a short demo of how to use the easing curves editor:
<details>
<summary>Click to show</summary>

![easing-tutorial1](https://user-images.githubusercontent.com/110764/87967505-c39b3500-ca73-11ea-910c-65d72c772ccb.gif)

</details>

## Exporting the Model
After making your model in Blockbench, you must export several things.

1. The actual model (`File` -> `Export` -> `GeckoLib Model`)
2. The texture (Right-click the texture in the `Textures` panel and `Save As`)
3. Optionally, the item display settings if you're in the Item mode. (`File` -> `Export` -> `GeckoLib Display Settings`)

# Common Issues
## I can't find the Geckolib Animated Model project type
You haven't installed the plugin, or Blockbench failed to load it. Ensure you've installed the Geckolib Animation Utils plugin in your Blockbench plugins, and restart Blockbench.