# **This wiki page assumes you are in the `Block/Item` setting in your GeckoLib blockbench model. Learn how to change this [here](https://github.com/bernie-g/geckolib/wiki/Getting-Started#creating-a-model)**

## Video Guides
<a href="http://www.youtube.com/watch?v=E_M_wRHATdY"><img src="http://img.youtube.com/vi/E_M_wRHATdY/0.jpg" width="240"></a>
<a href="http://www.youtube.com/watch?v=JlXMXE_qwgY"><img src="http://img.youtube.com/vi/JlXMXE_qwgY/0.jpg" width="240"></a>
    
# Item Animations
Item animations in GeckoLib are a bit tricky. Unlike Entities and TileEntities, Items are effectively singletons. The non-singleton wrapper object for Items is `ItemStack`s, but unfortunately we don't have much control over this. Therefore, pay close attention to how GeckoLib handles item differentiation, unless you want all your items animating at the same time.

## Creating An Animated Item
The process of creating an animated item is straightforward enough. Just make your item class implement [`IAnimatable`](https://github.com/bernie-g/geckolib-core/blob/master/src/main/java/software/bernie/geckolib3/core/IAnimatable.java) and [`ISyncable`](https://github.com/bernie-g/geckolib/blob/1.18/Forge/src/main/java/software/bernie/geckolib3/network/ISyncable.java). Then, override the necessary methods [like usual](https://github.com/bernie-g/geckolib/wiki/Entity-Animations#entity-class).

An example animated item class:

**Forge 1.18.2/1.19.2**

```java
    public class JackInTheBoxItem extends Item implements IAnimatable, ISyncable {
        private static final int ANIM_OPEN = 0;
    	public AnimationFactory factory = GeckoLibUtil.createFactory(this);
    
    	public JackInTheBoxItem(Properties properties) {
    		super(properties);
                GeckoLibNetwork.registerSyncable(this);
    	}
    	
    	private <P extends Item & IAnimatable> PlayState predicate(AnimationEvent<P> event) {
            return PlayState.CONTINUE;
        }
    
    	@Override
    	public void registerControllers(AnimationData data) {
            data.addAnimationController(new AnimationController(this, "controller", 20, this::predicate));
    	}
    
    	@Override
    	public AnimationFactory getFactory() {
    		return this.factory;
    	}

	@Override
	public InteractionResultHolder<ItemStack> use(Level world, Player player, InteractionHand hand) {
                // You don't have to use this the `use` Method, this just what triggers the following code for the animations to played and sync'd on servers.
		if (!world.isClientSide) {
			// Gets the item that the player is holding, should be a JackInTheBoxItem
			final ItemStack stack = player.getItemInHand(hand);
			final int id = GeckoLibUtil.guaranteeIDForStack(stack, (ServerLevel) world);
			// Tell all nearby clients to trigger this JackInTheBoxItem
			final PacketDistributor.PacketTarget target = PacketDistributor.TRACKING_ENTITY_AND_SELF.with(() -> player);
			GeckoLibNetwork.syncAnimation(target, this, id, ANIM_OPEN);
		}
		return super.use(world, player, hand);
	}

	@Override
	public void onAnimationSync(int id, int state) {
		if (state == ANIM_OPEN) {
			// Always use GeckoLibUtil to get AnimationControllers when you don't have
			// access to an AnimationEvent
			final AnimationController controller = GeckoLibUtil.getControllerForID(this.factory, id, CONTROLLER_NAME);

			if (controller.getAnimationState() == AnimationState.Stopped) {
				final LocalPlayer player = Minecraft.getInstance().player;
				if (player != null) {
					player.displayClientMessage(new TextComponent("Opening the jack in the box!"), true);
				}
				// If you don't do this, the popup animation will only play once because the
				// animation will be cached.
				controller.markNeedsReload();
				// Set the animation to open the JackInTheBoxItem which will start playing music
				// and
				// eventually do the actual animation. Also sets it to not loop
				controller.setAnimation(new AnimationBuilder().addAnimation("Soaryn_chest_popup", EDefaultLoopTypes.PLAY_ONCE));
			}
		}
	}
    }
```

**Fabric 1.18.2/1.19.2**

```java
    public class JackInTheBoxItem extends Item implements IAnimatable, ISyncable {
        private static final int ANIM_OPEN = 0;
        public AnimationFactory factory = GeckoLibUtil.createFactory(this);
    
        public JackInTheBoxItem(Settings properties) {
            super(properties);
            GeckoLibNetwork.registerSyncable(this);
        }
    
        private <P extends Item & IAnimatable> PlayState predicate(AnimationEvent<P> event) {
            return PlayState.CONTINUE;
        }
    
        @Override
        public void registerControllers(AnimationData data) {
            data.addAnimationController(new AnimationController(this, "controller", 20, this::predicate));
        }
    
        @Override
        public AnimationFactory getFactory() {
            return this.factory;
        }

	@Override
	public TypedActionResult<ItemStack> use(World world, PlayerEntity user, Hand hand) {
                // You don't have to use this the `use` Method, this just what triggers the following code for the animations to played and sync'd on servers.
		if (!world.isClient) {
			final int id = GeckoLibUtil.guaranteeIDForStack(user.getStackInHand(hand), (ServerWorld) world);
			GeckoLibNetwork.syncAnimation(user, this, id, ANIM_OPEN);
			for (PlayerEntity otherPlayer : PlayerLookup.tracking(user)) {
				GeckoLibNetwork.syncAnimation(otherPlayer, this, id, ANIM_OPEN);
			}
		}
		return super.use(world, user, hand);
	}

	@Override
	public void onAnimationSync(int id, int state) {
		if (state == ANIM_OPEN) {
			// Always use GeckoLibUtil to get AnimationControllers when you don't have
			// access to an AnimationEvent
			@SuppressWarnings("rawtypes")
			final AnimationController controller = GeckoLibUtil.getControllerForID(this.factory, id, controllerName);

			if (controller.getAnimationState() == AnimationState.Stopped) {
				final ClientPlayerEntity player = MinecraftClient.getInstance().player;
				if (player != null) {
					player.sendMessage(new LiteralText("Opening the jack in the box!"), true);
				}
				// If you don't do this, the popup animation will only play once because the
				// animation will be cached.
				controller.markNeedsReload();
				// Set the animation to open the JackInTheBoxItem which will start playing music
				// and
				// eventually do the actual animation. Also sets it to not loop
				controller.setAnimation(new AnimationBuilder().addAnimation("Soaryn_chest_popup", EDefaultLoopTypes.PLAY_ONCE));
			}
		}
	}
    }
```

## Creating an Item Renderer
Simply make a class that extends `GeoItemRenderer`, like so:

**Forge/Fabric 1.18.2/1.19.2**

```java
    public class JackInTheBoxRenderer extends GeoItemRenderer<JackInTheBoxItem> {
    	public JackInTheBoxRenderer() {
    		super(new JackInTheBoxModel());
    	}
    }
```
    
### Registering the Item Renderer

To register the renderer, simply call the `initializeClient` method in your item class.

**Forge 1.18.2**

```java
	@Override
	public void initializeClient(Consumer<IItemRenderProperties> consumer) {
		super.initializeClient(consumer);
		consumer.accept(new IItemRenderProperties() {
			private final BlockEntityWithoutLevelRenderer renderer = new JackInTheBoxRenderer();

			@Override
			public BlockEntityWithoutLevelRenderer getItemStackRenderer() {
				return renderer;
			}
		});
	}
```

**Forge 1.19.2**

```java
	@Override
	public void initializeClient(Consumer<IClientItemExtensions> consumer) {
		super.initializeClient(consumer);
		consumer.accept(new IClientItemExtensions() {
			private final BlockEntityWithoutLevelRenderer renderer = new JackInTheBoxRenderer();

			@Override
			public BlockEntityWithoutLevelRenderer getCustomRenderer() {
				return renderer;
			}
		});
	}
```

In fabric, you have to register the Renderer in your `onInitializeClient` method, like so:

**Fabric 1.18.2/1.19.2**

```java
    @Override
    public void onInitializeClient()  {
        GeoItemRenderer.registerItemRenderer(ItemRegistry.JACK_IN_THE_BOX, new JackInTheBoxRenderer());
    }
```
    
## Item Display Settings

**WARNING**

If you skip this step, your item will not render at all. Moreover, make sure to not remove the parent property in your exported display settings, or else the model will not render either.

First, export your item's display settings from blockbench as described [here](https://github.com/bernie-g/geckolib/wiki/Getting-Started#exporting-your-model)
Then, place the exported `.json` file in `resources/assets/<modid>/models/item`. Make sure the json file has the same name as your item's registry name.

## The Singleton Issue
Since Items are essentially singletons, we have to do some extra work to make them animated properly. 

- Make sure you never store a reference to any `AnimationController`'s you create. Those should only be created in `registerAnimationControllers()` and added to the `AnimationData` in that method.
- When you have access to an `AnimationEvent` or a `KeyframeEvent`, you can get access to that itemstack's controller using `#!java getController()`
- If you do not have access to either of those objects, such as when you're in `onItemRightClick()`, you can get the right `AnimationController` using `GeckoLibUtil.getControllerForStack(this.factory, stack, controllerName);`

If you are having trouble with this concept, look at the [JackInTheBoxItem](https://github.com/bernie-g/geckolib/blob/1.18/Forge/src/main/java/software/bernie/example/item/JackInTheBoxItem.java) example in GeckoLib's example mod. It's thoroughly commented and should help clear up the concept.