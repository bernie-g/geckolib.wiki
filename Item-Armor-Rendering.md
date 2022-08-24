# **This wiki page assumes you are in the `Entity` setting in your GeckoLib blockbench model. Learn how to change this [here](https://github.com/bernie-g/geckolib/wiki/Getting-Started#creating-a-model). This also assumes you are using the [ExtendedGeoEntityRenderer](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/geckolib3/renderers/geo/ExtendedGeoEntityRenderer.java).**

# Item and Armor Rendering

## Step 1: Prepare your model
For that, look at your model and think about where the armor parts (leg L/R, boot L/R, body, head, Arm L/R) should be.
For those bones, you add a sub bone to its name that begins with "armor"; without that, the system won't detect it. Then you add precisely one cube (or more, but it only cares about the first cube in the bone). That cube defines the size of the Armor for that armor bone; it will scale the Armor part to match the size of the first cube and isn't constrained to the standard sizes.

![](https://i.imgur.com/QjH4O3i.png)

Standard sizes of armor/biped parts (XYZ): 
- head (8/8/8)
- leg / arm / boot: (4/12/4)
- body: (8/12/4)

The library will also rotate the armor to match the rotation of your armor bone, exact with the position; your pivot points should fit the vanilla pivot points for biped models.

When you're done with your model, remember your armor bone names for Step 2.

Also, keep in mind that items or blocks **can't** be rendered on armor bones, so make sure your item/block bones won't be considered armor bones; by default, armor bone is a bone whose name starts with "armor". For convenience, name your item bones something like "itemHandRight" and your block bones like "blockHandRight".

## Step 2: Setting up the render

Then extend the [ExtendedGeoEntityRenderer](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/geckolib3/renderers/geo/ExtendedGeoEntityRenderer.java) and implement these methods:

- [getArmorForBone()](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/client/renderer/entity/ExampleExtendedRendererEntityRenderer.java#L89) returns the armor Item Stack for the armor bone, e.g., for your head-armor-bone you want to return the Item Stack that is equipped on the head slot, the returned Item Stack doesn't have to be of an armor item if that is the case it just won't render the armor
- [getEquipmentSlotForArmorBone()](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/client/renderer/entity/ExampleExtendedRendererEntityRenderer.java#L113): returns the equipment slot associated with the armor bone, e.g. for feet return FEET, for head return Head, etc
- [getArmorPartForBone()](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/client/renderer/entity/ExampleExtendedRendererEntityRenderer.java#L139): returns the part of the biped model (the armor model) associated with the bone, for head return armorModel.head, arm L/R: armorMode.left/rightArm, etc
- [getCameraTransformForItemAtBone()](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/client/renderer/entity/ExampleExtendedRendererEntityRenderer.java#L89): Used for item rendering, normally return NONE or ThirdPersonRightHand
- [getHeldItemForBone()](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/client/renderer/entity/ExampleExtendedRendererEntityRenderer.java#L32): used to get the item associated with a bone, return null if the bone does not have an item (this applies to all bones)
- [preRenderItem()](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/client/renderer/entity/ExampleExtendedRendererEntityRenderer.java#L57)/[postRenderItem()](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/client/renderer/entity/ExampleExtendedRendererEntityRenderer.java#L84): This is where you want to adjust positions/sclaes for a certain item
- [getHeldBlockForBone()](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/client/renderer/entity/ExampleExtendedRendererEntityRenderer.java#L166): used to get the block state of the block associated with a bone. Return null if the bone does not have a block
- [preRenderBlock()](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/client/renderer/entity/ExampleExtendedRendererEntityRenderer.java#L171)/[postRenderBlock()](https://github.com/bernie-g/geckolib/blob/1.18/src/main/java/software/bernie/example/client/renderer/entity/ExampleExtendedRendererEntityRenderer.java#L176): same as pre/postRenderItem but for blocks

### For item/block rendering: I recommend adding a bone with exactly one cube with the size of 0/0/0; it will try to render an item at that bone's position; you'll need to fill out the getHeldItemForBone and getCameraTransformForItemAtBone methods for it to work

## Arm pivot points
The pivot has to be located on the arm's inner side (the side next to the body) for standard biped arms.
For the standard-sized arm (12 units long on the y axis), the pivot has to be moved two units down from the top plane of the arm bone.
For arms that are any other size on the y axis, it needs to be moved 2*(<your arm's y length>/12) units down.