# FAQ's
Occasionally you may run into issues with GeckoLib. Before submitting an issue, please read through this page first.

## Animation only plays once

Make sure that you set your animation to loop in BlockBench. You can always use the overload of `AnimationBuilder#setAnimation()` that takes a loop parameter. This will override the loop value set in BlockBench.


## Animations don't play with Shaders!

This is likely the animation using transition ticks in it's controller, due to the changes that Optifine and Iris does to the render of Minecraft, this breaks the transitions and the animation doesn't play. This would be on Optifine and Iris to fix as it's an external change.

## Animations take too long/too short to transition

Make sure your transition length is in ticks. You can change this value in the `AnimationController` constructor or by setting the field directly.


## java.lang.NullPointerException: Unexpected error at net.minecraft.client.renderer.entity.EntityRendererManager.shouldRender

If you get this crash, ensure you're registering your entity renderer. This issue only occurs when not registering correctly.

If you've done this for your entity and you're still getting this crash, try removing any `@OnlyIn`'s or `@SideOnly`'s above your method.

If you still have problems, feel free to ask in our [discord](https://discord.com/invite/MNQcKxB) or make a Github issue.

## How can I make player animations/custom player model/player replacer?
At first: Geckolib is **NOT** a dedicated player animation library.
If you want player animations, please look into [playerAnimator](https://github.com/KosmX/minecraftPlayerAnimator), which is built just for this use and is used in mods such as [Better Combat](https://www.curseforge.com/minecraft/mc-mods/better-combat-by-daedelus) and [Emotecraft](https://www.curseforge.com/minecraft/mc-mods/emotecraft).


See the discord for it here!: [![Discord](https://img.shields.io/discord/737216980095991838?color=blue&label=Discord&logo=Discord&logoColor=blue&style=for-the-badge)](https://discord.gg/x22jkxRpsD)

## How can I make attack animations?
### Basic Attacks
Please see the following guides

<a href="https://www.youtube.com/watch?v=p5DHJHBevPM"><img src="http://img.youtube.com/vi/p5DHJHBevPM/0.jpg" width="240"></a>
<a href="https://www.youtube.com/watch?v=_Ob2XCsfboI"><img src="http://img.youtube.com/vi/_Ob2XCsfboI/0.jpg" width="240"></a>

### Advanced Attacks/Longer then 0.5 seconds
Sync data with the client whenever your entity attacks. You can do that using custom packets or SyncedData.
The critical point is that attack and AI logic runs on the server. Geckolib animations and the predicates run on the client.

For an example, please look at how the Ghast works. The Ghast changes its texture whenever it attacks. The same logic applies to running attack animations.

Live examples: 

Forge: https://github.com/AzureDoom/MCDoom/blob/forge1.18/src/main/java/mod/azure/doom/entity/ai/goal/DemonAttackGoal.java#L60

Fabric: https://github.com/AzureDoom/MCDoom/blob/fabric1.18/src/main/java/mod/azure/doom/entity/ai/goal/DemonAttackGoal.java#L60

## I can't find ExtendedGeoEntityRenderer on 1.12.2 (or any other unsupported version)!?!?
The version you are using is no longer supported. It will no longer receive any updates.
Either backport the features on your own or recreate your own version.

## Custom HitBoxes
Hitboxes are **not** covered by Geckolib. Hitboxes are handled on the server, not on the client.
To make your mob's hitbox match the model: You can't do that.

The reasons? Simply put, the hitboxes are limited to axis-aligned cubes (only the height and width (depth is the same as width) can be changed, and the box can not be rotated).

Also, the hitbox doesn't need to 100% match the model; almost all Minecraft hitboxes are bigger than the actual model.
You'll need to make a multipart entity to make a hitbox that consists of more than just one cube. Your entity will consist of a "parent" (the actual entity) and a collection of other hitbox entities that define the rest of the hitbox as multiple smaller parts. The collision box is handled by the parent here. 

Please ask how to do this on servers like mmd or the modloader discords. **DON'T** ask for this on the Geckolib discord.
Again, this is not geckolib related at all!
Example: [Chocolate Quest - Exterminator boss (1.16.5)](https://github.com/TeamChocoQuest/ChocolateQuestRepoured/blob/master/src/main/java/team/cqr/cqrepoured/entity/boss/exterminator/EntityCQRExterminator.java)