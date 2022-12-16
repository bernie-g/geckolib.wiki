# FAQ's
Occasionally you may run into issues with GeckoLib. Before submitting an issue, please read through this page first.

## Animations don't play with Shaders!

This is likely the animation using transition ticks in it's controller, due to the changes that Optifine and Iris does to the render of Minecraft, this breaks the transitions and the animation doesn't play. This would be on Optifine and Iris to fix as it's an external change.

## Animation only plays once

Make sure that you set your animation to loop in BlockBench. You can always use the override of `RawAnimation.begin().then()` that takes an [Animation.LoopType](https://github.com/bernie-g/geckolib/blob/main/Forge/core/src/main/java/software/bernie/geckolib/core/animation/Animation.java#L39-L46) parameter. This will override the loop value set in BlockBench.

## java.lang.NullPointerException: Unexpected error at net.minecraft.client.renderer.entity.EntityRendererManager.shouldRender

If you get this crash, ensure you're registering your entity renderer. This issue only occurs when not registering correctly.

If you've done this for your entity and you're still getting this crash, try removing any `@OnlyIn`'s or `@SideOnly`'s above your method.

If you still have problems, feel free to ask in our [discord](https://discord.com/invite/MNQcKxB) or make a Github issue.

## How can I make player animations/custom player model/player replacer?
At first: Geckolib is **NOT** a dedicated player animation library.
If you want player animations, please look into [playerAnimator](https://github.com/KosmX/minecraftPlayerAnimator), which is built just for this use and is used in mods such as [Better Combat](https://www.curseforge.com/minecraft/mc-mods/better-combat-by-daedelus) and [Emotecraft](https://www.curseforge.com/minecraft/mc-mods/emotecraft).


See the discord for it here!: [![Discord](https://img.shields.io/discord/737216980095991838?color=blue&label=Discord&logo=Discord&logoColor=blue&style=for-the-badge)](https://discord.gg/x22jkxRpsD)

## Custom HitBoxes
Hitboxes are **not** covered by Geckolib. Hitboxes are handled on the server, not on the client.
To make your mob's hitbox match the model: You can't do that.

The reasons? Simply put, the hitboxes are limited to axis-aligned cubes (only the height and width (depth is the same as width) can be changed, and the box can not be rotated).

Also, the hitbox doesn't need to 100% match the model; almost all Minecraft hitboxes are bigger than the actual model.
You'll need to make a multipart entity to make a hitbox that consists of more than just one cube. Your entity will consist of a "parent" (the actual entity) and a collection of other hitbox entities that define the rest of the hitbox as multiple smaller parts. The collision box is handled by the parent here. 

Please ask how to do this on servers like mmd or the modloader discords. **DON'T** ask for this on the Geckolib discord.
Again, this is not geckolib related at all!
Example: [Chocolate Quest - Exterminator boss (1.16.5)](https://github.com/TeamChocoQuest/ChocolateQuestRepoured/blob/master/src/main/java/team/cqr/cqrepoured/entity/boss/exterminator/EntityCQRExterminator.java)