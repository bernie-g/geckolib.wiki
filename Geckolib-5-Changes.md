# Upgrading from GeckoLib 4.x to 5.0
GeckoLib5 was once again a substantial overhaul of the entire library. Unlike GeckoLib4 however, this one was prompted by Mojang's extensive internal rendering pipeline changes; forcing GeckoLib to adapt and change.

Fundamentally, these changes may feel like a slight downgrade to the developer experience, but this was a requirement of Mojang's new rendering changes, and ultimately represents a significant improvement to performance and capability in the future as Mojang moves to things like native shaders, multi-threaded rendering, and more.

# Table of Contents
- [Conceptual Changes](#conceptual-changes)
- [Changes Summary](#changes-summary)
  - [Class Renames](#class-renames)
  - [Class Removals](#class-removals)
  - [Package Changes](#package-changes)
  - [Method Renames](#method-renames)

# Changes
> [!NOTE]
> This page does not constitute a complete list of all changes. It merely lists the bulk of them, aiming to cover critical or notable changes especially.

## Conceptual Changes
### Mojang's Rendering Changes
Beginning in 1.21, Mojang began to make moves towards separating the game thread from the render thread. This meant that at the time of rendering an object, the object did not exist. For example; if you were rendering an entity, the entity was not known to the renderer at all, at any stage of the rendering process.

The reason for this was somewhat unclear at the beginning, although eagle-eyed developers could see the direction it was heading.\
This continued to expand in scope throughout the various 1.21 version updates. At first, GeckoLib obscured the changes, by simply ignoring vanilla and holding onto the entity throughout the process. It has become increasingly clear however that Mojang intends to not only continue with this change, but expand it into other rendering areas.

## GeckoLib's Changes
GeckoLib, for its part, had to acknowledge Mojang's move to a separate rendering pipeline. This was problematic however, as GeckoLib was built from the ground up on the idea that the renderer <u>always</u> had ownership of the object it was rendering, at all times. Everything right down from the renderer itself, to the way GeckoLib parsed Molang, operated on the paradigm of render target ownership.



## Changes Summary
### Class Renames
- `Keyframes` -> `KeyframeMarkers`
- `GeckoLibCache` -> `GeckoLibResources`
- `GeoEntityRenderState` -> `GeoRenderState`

### Class Removals
- `EntityModelData`
- `DeferredGeoRenderProvider`
- `InternalUtil`
- `FileLoader`
- `Color`
- `DynamicGeoBlockRenderer`
- `DynamicGeoEntityRenderer`
- `DynamicGeoItemRenderer`
- `AnimationPointQueue`

### Package Changes
The below classes were not removed, but had their package location changed
- `AnimatableManager`
- `ContextAwareAnimatableManager`
- `AnimationController`
- `AnimationProcessor`
- `AnimationState`
- `AutoPlayingSoundKeyframeHandler`

### Method Renames
- `AnimatableManager#setData` -> `AnimatableManager#setAnimatableData`
- `AutoGlowingTexture#getEmissiveResource` -> `AutoGlowingTexture##getOrCreateEmissiveTexture`
- `AnimationController#process` -> `AnimationController#startTick`