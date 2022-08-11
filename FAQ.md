# FAQ's
Occasionally you may run into issues with GeckoLib. Before submitting an issue, please read through this page first.

## Animation only plays once

Make sure that you set your animation to loop in blockbench. You can always use the overload of `AnimationBuilder#setAnimation()` that takes a loop parameter. This will override the loop value set in blockbench.


## Animations take too long/too short to transition

Make sure your transition length is in ticks. You can change this value in the `AnimationController` constructor or by setting the field directly.


## java.lang.NullPointerException: Unexpected error at net.minecraft.client.renderer.entity.EntityRendererManager.shouldRender

If you get this crash, make sure you're actually registering your entity renderer. This issue only occurs when not actually registering properly.

If you've done this for your entity and you're still getting this crash, try removing any `@OnlyIn`'s or `@SideOnly`'s above your method.

If you still have problems, feel free to ask in our [discord](https://discord.com/invite/MNQcKxB) or make a Github issue.

## How can i make player animations / custom player model / player replacer?
At first: Geckolib is **NOT** a dedicated player animation library.
If you want player animations please really think about it if it is absolutely necessary. Player animations in general are pretty good at breaking other mod's rendering, they should be avoided if possible.
The less-breaking approach would be to not use geckolib for that task and instead one should use mixins to manipulate the player model and renderer.
For a geckolib solution you can look at this repository: https://github.com/KosmX/fabricPlayerAnimation

## How can I make attack animations?
Simply sync data to the client whenever your entity attacks. You can do that using custom packets or SyncedData.
The important point is that attack and AI logic runs on the server. Geckolib animations and the predicates run on the client.

For an example please look at how the Ghast works. The Ghast changes it's texture whenever it attacks. The same logic applies to running attack animations.

Live examples: 

Forge: https://github.com/AzureDoom/MCDoom/blob/forge1.18/src/main/java/mod/azure/doom/entity/ai/goal/DemonAttackGoal.java#L60

Fabric: https://github.com/AzureDoom/MCDoom/blob/fabric1.18/src/main/java/mod/azure/doom/entity/ai/goal/DemonAttackGoal.java#L60

## I can't find ExtendedGeoEntityRenderer on 1.12.2 (or any other unsupported version)!?!?
The version you are using is no longer supported. It will no longer receive any updates.
Either backport the features on your own or recreate your own version.

## Custom hitboxes
Hitboxes are **not** covered by Geckolib. Hitboxes are handled on the server, not on the client.
To make your mob's hitbox match the model: You can't do that.

The reasons? Well, simply put the hitboxes are limited to axis aligned cubes (only the height and width (depth is the same as width) can be changed and the box can not be rotated).

Also the hitbox doesn't really need to 100% match the model, pretty much all minecraft hitboxes are bigger than the actual model.
To make a hitbox that consists of more than just one cube you'll need to make a multipart entity. Basically your entity will consists of a "parent" (the actual entity) and a collection of additional hitbox entities that define the rest of the hitbox as multiple smaller parts. The collision box is handled by the parent here. 

On how to do this please ask on servers like mmd, or the modloader discords. **DON'T** ask for this on the Geckolib discord.
Again, this is not geckolib related at all!
Example: [Chocolate Quest - Exterminator boss (1.16.5)](https://github.com/TeamChocoQuest/ChocolateQuestRepoured/blob/master/src/main/java/team/cqr/cqrepoured/entity/boss/exterminator/EntityCQRExterminator.java)