# Pre-word
Because blocks in Minecraft are static objects, it is not possible to outright a block without it also having a `BlockEntity/TileEntity`. This is because GeckoLib leverages the `BlockEntityRenderer` system to render animated blocks.

To make a GeckoLib-animated block, you will need to ensure your block has an associated `BlockEntity/TileEntity`.
You can find find information on doing so here for [Forge](https://docs.minecraftforge.net/en/1.18.x/blockentities/) and [Fabric](https://fabricmc.net/wiki/tutorial:blockentity)

Your `BlockEntity` should then implement `IAnimatable`, not the block itself.

# Video Guides
<a href="http://www.youtube.com/watch?v=EpGenTQthvY"><img src="http://img.youtube.com/vi/EpGenTQthvY/0.jpg" width="240"></a>
<a href="http://www.youtube.com/watch?v=s9r4PrcmWI8"><img src="http://img.youtube.com/vi/s9r4PrcmWI8/0.jpg" width="240"></a>

# Disabling the Vanilla Renderer
By default, Minecraft will search for a blockstate file in your assets folder to figure out how to render your block. Since the GeckoLib renderer does everything differently, you'll need to disable this functionality.

All you need to do is override this method in your block class:

**Forge 1.18.2/1.19.2**

```java
        @Override
	public RenderShape getRenderShape(BlockState state) {
		return RenderShape.ENTITYBLOCK_ANIMATED;
	}
```

**Fabric 1.18.2/1.19.2**

```java
        @Override
	public BlockRenderType getRenderType(BlockState state) {
		return BlockRenderType.ENTITYBLOCK_ANIMATED;
	}
```
    
## Creating a Tile Entity Renderer
To create the GeckoLib tile entity renderer, simply create a new class that extends `GeoBlockRenderer`. Then, pass in a new instance of your model in the super constructor call.

**Forge 1.18.2/1.19.2**

```java
    public class FertilizerTileRenderer extends GeoBlockRenderer<FertilizerTileEntity> {
        public FertilizerTileRenderer(BlockEntityRendererProvider.Context rendererDispatcherIn) {
            super(rendererDispatcherIn, new FertilizerModel());
        }
    }
```

**Fabric 1.18.2/1.19.2**
```java
    public class FertilizerTileRenderer extends GeoBlockRenderer<FertilizerTileEntity> {
    	public FertilizerTileRenderer() {
		super(new BotariumModel());
    	}
    }
```
    
    
### Registering the Renderer
To register your renderer, place this method call in your `EntityRenderersEvent.RegisterRenderers` event handler (or `onInitializeClient` in Fabric):

**Forge 1.18.2/1.19.2**

```java
    @SubscribeEvent
    public static void registerRenderers(final EntityRenderersEvent.RegisterRenderers event) {
        event.registerBlockEntityRenderer(TileRegistry.BOTARIUM_TILE.get(), BotariumTileRenderer::new);
    }
```
	
**Fabric 1.18.2/1.19.2**

```java
    @Override
    public void onInitializeClient() {
        BlockEntityRendererRegistry.register(TileRegistry.BOTARIUM_TILE, (BlockEntityRendererFactory.Context rendererDispatcherIn) -> new BotariumTileRenderer());
    }
```
    
# **NOTE**
GeckoLib handles block rotations automatically, so if your block is directional the GeckoLib renderer will turn it automatically. However, if you need to do something special with rotations or disable them completely, simply override `rotateBlock` in `GeoBlockRenderer`
