# Pre-word
Because Minecraft only ever keeps one instance of any given Item, GeckoLib animations for items need to be handled slightly differently.
Where objects like Entities and BlockEntities can have their animations handled directly, Items need to make sure it's matching up with its respective synced equivalent.

Ensure you're thoroughly reading the examples and descriptions on this page to determine the required differences.

# Table of Contents
- [Steps](#steps)
- [Full Video Guides](#full-video-guides)
- [The Item Class](#the-item-class)
  - [Triggerable Animations](#the-item-class)
  - [Perspective-Aware Animation Handling](#perspective-aware-animation-handling)
- [The Item Display Json](#the-item-display-json)
  - [Example Item Display Json](#example-item-display-json)
- [The Renderer](#the-renderer)
  - [Creating the Class](#creating-the-class)
  - [Registering the Renderer](#registering-the-renderer)
- [Example Item Class](#registering-the-renderer)
- [Common Issues](#common-issues)
  - [My item is just a black & purple cube](#my-item-is-just-a-black--purple-cube)
  - [My item's particles are black & purple](#my-items-particles-are-black--purple)
  - [My item is completely invisible](#my-item-is-completely-invisible)
  - [I can't replay an animation after it has played](#i-cant-replay-an-animation-after-it-has-played)

# Steps
Creating a GeckoLib item requires the following steps:
1. [Creating your Blockbench Model](https://github.com/bernie-g/geckolib/wiki/Making-Your-Models-(Blockbench))
2. [Creating your Geo Model](https://github.com/bernie-g/geckolib/wiki/Geo-Models-(Geckolib4))
3. [Creating your item display json](#the-item-display-json)
4. [Creating your item class](#the-item-class)
5. [Creating and registering your renderer](#the-renderer)

Steps #1 and #2 will not be covered on this page, instead visit their respective links for info.
This page will focus on steps #3, #4, and #5

# Full Video Guides
<details>
<summary>Neo/Forge</summary>

<a href="https://www.youtube.com/watch?v=j3qNxdib6OU"><img src="http://img.youtube.com/vi/j3qNxdib6OU/0.jpg" width="220"></a>

</details>
<details>
<summary>Fabric</summary>

<a href="https://www.youtube.com/watch?v=lYn92EXExM0"><img src="http://img.youtube.com/vi/lYn92EXExM0/0.jpg" width="220"></a>

</details>

# The Item Class
<details>
<summary>Quick Summary</summary>

1. Implement [`GeoItem`](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/animatable/GeoItem.java)
2. Register as a [`synced animatable`](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/animatable/SingletonGeoAnimatable.java#L30)
3. Override `getAnimatableInstanceCache` and `registerControllers`
4. Instantiate a new `AnimatableInstanceCache ` via `GeckoLibUtil.createInstanceCache(this)` at the top of your item class and return it in `getAnimatableInstanceCache`
5. Add any controllers you want for animations in `registerControllers`
5. Reference your renderer

</details>

There are a few things needed to set up a GeckoLib item class.

The first is to implement [`GeoItem`](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/animatable/GeoItem.java) on your item class, and override the two methods your IDE will tell you to override.
This interface is the base for animatable items in GeckoLib, and lets the various other features of the mod pick up your item as an animatable one.

Next, we'll create an instance of an `AnimatableInstanceCache` for our item. This stores our animatable instance so that it can be retrieved by the renderer and other outside areas.

To do this, we'll instantiate a new cache via `GeckoLibUtil.createInstanceCache(this)` at the top of your item class, caching it in a final variable.

Next, we'll override `getAnimatableInstanceCache` in our item class if it hasn't been done already, and return the factory instance we just created.

And finally, override `registerControllers` in your item class. This method is called when your item is first being used for animations, and is where you define your actual animation handling.

This finalises the base setup for an animatable Item. However because of the nature of items, with these steps alone you'll only be able to do animations based on the client-side state of the itemstack, which often isn't very useful.

To rectify this, we need to do a couple extra things.

## Triggerable animations
GeckoLib4 adds the ability to trigger animations remotely, from the server side. This greatly simplifies the process of handling animations from the server side.

See: [Triggerable Animations](https://github.com/bernie-g/geckolib/wiki/Triggerable-Animations-(Geckolib4)) for more information

## Perspective-Aware Animation Handling
You may want your item's animations to only show in first-person, or only in third-person, or some other setup.
To do this, we need to override [`GeoItem#isPerspectiveAware`](https://github.com/bernie-g/geckolib/blob/6e5330991dadb8ff1ed9d6fe5b6e8068c6d39981/common/src/main/java/software/bernie/geckolib/animatable/GeoItem.java#L85) in our item class, returning `true`.

Then, in your controller predicate, you can get the current render perspective via `state.getData(DataTickets.ITEM_RENDER_PERSPECTIVE)`.

From there, you can handle your predicate based on the render perspective. This will cause your predicate to be called for each render perspective currently being rendered each render pass, allowing you to treat your predicate as a separate, non-colliding context for each render perspective.

# The item display json
As with all items in Minecraft (both GeckoLib and non), an item display json is required.

This is the `.json` file that sits in your `assets/<modid>/models/item` folder that determines the item's rotation, scaling, and positioning when rendering.
In GeckoLib's case, it is the entrypoint that tells the game to get GeckoLib to render your item instead of treating it like a vanilla item.

This is done by including `"parent": "builtin/entity"` in the json file.

## Example item display json
```json
{
  "parent": "builtin/entity"
}
```

# The Renderer
To then get the item rendering, we'll need to make a renderer then register it.
Due to the nature of items, this requires a little more work than is usual to register.

## Creating the class
To make the renderer itself, just make a class that extends `GeoItemRenderer`, passing in the `GeoModel` instance to the constructor

### Example Renderer Class
```java
    public class ExampleItemRenderer extends GeoItemRenderer<ExampleItem> {
    	public ExampleItemRenderer() {
    		super(new ExampleItemModel());
    	}
    }
```

## Registering the Renderer
Item renderers get registered a little differently to other renderers, and GeckoLib utilises the same system, so we need to be aware of the correct method of registration.

<details>
<summary>1.19.3->1.20.6</summary>

Registering the renderer differs slightly between Forge and Fabric, so for convenience the below section is split into two.

<details>
<summary>Forge Registration</summary>

### Using IClientItemExtensions
On more modern versions of Forge, Forge provides a client-interfacing handler for item-specific functionalities.
GeckoLib utilises this to render, so we'll need to implement this in our item class.

See below for an example implementation of this:
```java
	@Override
	public void initializeClient(Consumer<IClientItemExtensions> consumer) {
		consumer.accept(new IClientItemExtensions() {
			private ExampleItemRenderer renderer = null;
			// Don't instantiate until ready. This prevents race conditions breaking things
			@Override public BlockEntityWithoutLevelRenderer getItemStackRenderer() {
				if (this.renderer == null)
					this.renderer = new ExampleItemRenderer();

				return renderer;
			}
		});
	}
```

</details>

<details>
<summary>Fabric Registration</summary>

GeckoLib implements a dynamic render retrieving system for animatable items, to allow for flexible render handling.
We will use this to implement our GeoItem's renderer

To do this, we need to do a few things.
First, we create and cache a new renderProvider in our item. This is done via `GeoItem#makeRenderer`, and **MUST** be stored as `Supplier<Object>`

```java
private final Supplier<Object> renderProvider = GeoItem.makeRenderer(this);
```

Then, we override `getRenderProvider`, and return this provider

```java
@Override
public Supplier<Object> getRenderProvider() {
	return this.renderProvider;
}
```

And finally, we override `createRenderer`, and give the consumer a new `RenderProvider`, which tells GeckoLib how to find our renderer.

```java
@Override
public void createRenderer(Consumer<Object> consumer) {
	consumer.accept(new RenderProvider() {
		private ExampleItemRenderer renderer;

		@Override
		public BlockEntityWithoutLevelRenderer getCustomRenderer() {
			if (this.renderer == null)
				this.renderer = new ExampleItemRenderer();

			return this.renderer;
		}
	});
}
```

You can alternatively use Fabric's built-in item renderer registration method - though no guarantee is made for 100% compatibility with this option in the future if further functionality is required.

</details>

</details>
<details>
<summary>1.21.1+</summary>

GeckoLib implements a dynamic render retrieving system for animatable items, to allow for flexible render handling.
We will use this to implement our GeoItem's renderer

To do this, we need to override `createGeoRenderer`, and provide the consumer a new instance of `GeoRenderProvider`.
Then, we override `getGeoItemRenderer` in that, and cache-return our renderer instance

```java
@Override
public void createGeoRenderer(Consumer<GeoRenderProvider> consumer) {
	consumer.accept(new GeoRenderProvider() {
		private ExampleItemRenderer renderer;

		@Override
		public BlockEntityWithoutLevelRenderer getGeoItemRenderer() {
			if (this.renderer == null)
				this.renderer = new ExampleItemRenderer();

			return this.renderer;
		}
	});
}
```

You can alternatively use Forge/NeoForge/Fabric's built-in item renderer registration methods - though no guarantee is made for 100% compatibility with this option in the future if further functionality is required.

</details>

# Example Item Class
<details>
<summary>1.19.3->1.20.6</summary>

<details>
<summary>Forge</summary>

```java
public class ExampleItem extends Item implements GeoItem {
	private static final RawAnimation ACTIVATE_ANIM = RawAnimation.begin().thenPlay("use.activate");
	private final AnimatableInstanceCache cache = GeckoLibUtil.createInstanceCache(this);

	public ExampleItem(Properties properties) {
		super(properties);

		// Register our item as server-side handled.
		// This enables both animation data syncing and server-side animation triggering
		SingletonGeoAnimatable.registerSyncedAnimatable(this);
	}

	// Utilise the existing forge hook to define our custom renderer
	@Override
	public void initializeClient(Consumer<IClientItemExtensions> consumer) {
		consumer.accept(new IClientItemExtensions() {
			private ExampleItemRenderer renderer;

			@Override
			public BlockEntityWithoutLevelRenderer getCustomRenderer() {
				if (this.renderer == null)
					this.renderer = new ExampleItemRenderer();

				return this.renderer;
			}
		});
	}

	@Override
	public void registerControllers(AnimatableManager.ControllerRegistrar controllers) {
		controllers.add(new AnimationController<>(this, "Activation", 0, state -> PlayState.STOP)
				.triggerableAnim("activate", ACTIVATE_ANIM));
				// We've marked the "activate" animation as being triggerable from the server
	}

	// Let's handle our use method so that we activate the animation when right-clicking while holding the box
	@Override
	public InteractionResultHolder<ItemStack> use(Level level, Player player, InteractionHand hand) {
		if (level instanceof ServerLevel serverLevel)
			triggerAnim(player, GeoItem.getOrAssignId(player.getItemInHand(hand), serverLevel), "Activation", "activate");

		return super.use(level, player, hand);
	}

	@Override
	public AnimatableInstanceCache getAnimatableInstanceCache() {
		return this.cache;
	}
}
```

</details>

<details>
<summary>Fabric</summary>

```java
public final class ExampleItem extends Item implements GeoItem {
	private static final RawAnimation ACTIVATE_ANIM = RawAnimation.begin().thenPlay("use.activate");
	private final AnimatableInstanceCache cache = GeckoLibUtil.createInstanceCache(this);
	private final Supplier<Object> renderProvider = GeoItem.makeRenderer(this);

	public ExampleItem(Properties properties) {
		super(properties);

		// Register our item as server-side handled.
		// This enables both animation data syncing and server-side animation triggering
		SingletonGeoAnimatable.registerSyncedAnimatable(this);
	}

	// Utilise our own render hook to define our custom renderer
	@Override
	public void createRenderer(Consumer<Object> consumer) {
		consumer.accept(new RenderProvider() {
			private ExampleItemRenderer renderer;

			@Override
			public BlockEntityWithoutLevelRenderer getCustomRenderer() {
				if (this.renderer == null)
					this.renderer = new ExampleItemRenderer();

				return this.renderer;
			}
		});
	}

	@Override
	public Supplier<Object> getRenderProvider() {
		return this.renderProvider;
	}

	@Override
	public void registerControllers(AnimatableManager.ControllerRegistrar controllers) {
		controllers.add(new AnimationController<>(this, "Activation", 0, state -> PlayState.STOP)
				.triggerableAnim("activate", ACTIVATE_ANIM));
				// We've marked the "activate" animation as being triggerable from the server
	}

	// Let's handle our use method so that we activate the animation when right-clicking while holding the box
	@Override
	public InteractionResultHolder<ItemStack> use(Level level, Player player, InteractionHand hand) {
		if (level instanceof ServerLevel serverLevel)
			triggerAnim(player, GeoItem.getOrAssignId(player.getItemInHand(hand), serverLevel), "Activation", "activate");

		return super.use(level, player, hand);
	}

	@Override
	public AnimatableInstanceCache getAnimatableInstanceCache() {
		return this.cache;
	}
}
```

</details>
</details>
<details>

<summary>1.21.1+</summary>

```java
public final class ExampleItem extends Item implements GeoItem {
	private static final RawAnimation ACTIVATE_ANIM = RawAnimation.begin().thenPlay("use.activate");
	private final AnimatableInstanceCache cache = GeckoLibUtil.createInstanceCache(this);

	public ExampleItem(Properties properties) {
		super(properties);

		// Register our item as server-side handled.
		// This enables both animation data syncing and server-side animation triggering
		SingletonGeoAnimatable.registerSyncedAnimatable(this);
	}

	// Utilise our own render hook to define our custom renderer
	@Override
	public void createGeoRenderer(Consumer<GeoRenderProvider> consumer) {
		consumer.accept(new GeoRenderProvider() {
			private ExampleItemRenderer renderer;

			@Override
			public BlockEntityWithoutLevelRenderer getGeoItemRenderer() {
				if (this.renderer == null)
					this.renderer = new ExampleItemRenderer();

				return this.renderer;
			}
		});
	}

	@Override
	public void registerControllers(AnimatableManager.ControllerRegistrar controllers) {
		controllers.add(new AnimationController<>(this, "Activation", 0, state -> PlayState.STOP)
				.triggerableAnim("activate", ACTIVATE_ANIM));
				// We've marked the "activate" animation as being triggerable from the server
	}

	// Let's handle our use method so that we activate the animation when right-clicking while holding the box
	@Override
	public InteractionResultHolder<ItemStack> use(Level level, Player player, InteractionHand hand) {
		if (level instanceof ServerLevel serverLevel)
			triggerAnim(player, GeoItem.getOrAssignId(player.getItemInHand(hand), serverLevel), "Activation", "activate");

		return super.use(level, player, hand);
	}

	@Override
	public AnimatableInstanceCache getAnimatableInstanceCache() {
		return this.cache;
	}
}
```

</details>

# Common Issues
## My item is just a black & purple cube
You haven't put in an item model json (the one in the `models/item` folder). **All** items need an item model json.

## My item's particles are black & purple
You haven't set the item's particle texture in the item model json (the one in the `models/item` folder). Ensure you add it, just like you would for a non-GeckoLib item

## My item is completely invisible
Your item model json (the one in your `models/item` folder) is missing a bit that says `"parent": "builtin/entity"`. 

Add it manually as needed

## I get an error saying `BipedEntityModel not found` or `HumanoidModel not found`
You likely have a development environment that utilises split sources - where your client code is specifically separated from the rest of your code. Your `GeoItemRenderer` and its associated code need to be in your client sources, not common.

See [here](https://wiki.geckolib.com/docs/geckolib5/items/applying-the-item-renderer#split-sources) for instructions on how to do so.

## I can't replay an animation after it has played
You have either forgotten to reset the animation after should have completed (see: [`DefaultAnimations#genericAttackController`](https://github.com/bernie-g/geckolib/blob/749fd12dcb0da75cd64d02a659b7865964b2f956/common/src/main/java/software/bernie/geckolib/constant/DefaultAnimations.java#L163)),
or you have accidentally set your animation's loop type as `hold_on_last_frame` in your animation JSON.