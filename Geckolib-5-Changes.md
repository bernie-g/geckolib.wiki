# Upgrading from GeckoLib 4.x to 5.0
GeckoLib5 was once again a substantial overhaul of the entire library. Unlike GeckoLib4 however, this one was prompted by Mojang's extensive internal rendering pipeline changes; forcing GeckoLib to adapt and change.

Fundamentally, these changes may feel like a slight downgrade to the developer experience, but this was a requirement of Mojang's new rendering changes, and ultimately represents a significant improvement to performance and capability in the future as Mojang moves to things like native shaders, multi-threaded rendering, and more.

# Table of Contents
- [Changes Summary](#changes-summary)
  - [Class Renames](#class-renames)
  - [Class Removals](#class-removals)
  - [Package Changes](#package-changes)
  - [Method Renames](#method-renames)

# Changes
> [!NOTE]
> This page does not constitute a complete list of all changes. It merely lists the bulk of them, aiming to cover critical or notable changes especially.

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