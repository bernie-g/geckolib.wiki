# Overview
RenderStates are Mojang's new way of handling rendering.
Starting in the early 1.21 versions with just Entity renderers; the idea is that instead of the renderer having access to the rendered object at all times,
the renderer simply collects a copy of immutable data that it needs from the rendered object, then operates on that.

This may seem a bit wasteful, but the benefits become a bit clearer when you consider multithreading.
Now, because the renderer is operating on immutable data, it doesn't have to take ownership of the object and prevent anything else
from working on it while it renders.
What this means is that the game is now free to render _simultaneously_ with the game running, rather than stopping it every time to render.

Currently, the game does not yet take advantage of this benefit while Mojang continues to work on the system, but once they have finished
moving everything (yes, everything) over to it, we will begin to see the benefits. We could see <b><u>huge</b></u> FPS increases, among a number of other benefits.

# Table of Contents
- [How does this affect GeckoLib?](#how-does-this-affect-geckolib)
  - [Mojang only does Entity RenderStates, why does GeckoLib do it for everything?](#mojang-only-does-entity-renderstates-why-does-geckolib-do-it-for-everything)
  - [This is more annoying to work with than before!](#this-is-more-annoying-to-work-with-than-before)
- [How does it work?](#how-does-it-work)
  - [The GeoRenderState](#the-georenderstate)
    - [Contents](#contents)
    - [Default Handling](#default-handling)
    - [Usage](#usage)
      - [Using DataTickets](#using-datatickets)
      - [Extending the default RenderState](#extending-the-default-renderstate)
- [Covariant Types](#covariant-types)

# How does this affect GeckoLib?
GeckoLib is a rendering library. That means that any systemic changes Mojang decides to make to Minecraft; we have to account for.

This does unfortunately mean that there's a non-negligible adjustment required for both GeckoLib and mods that use GeckoLib.
We are unfortunately left without a choice, however, as once Mojang flips the lever, GeckoLib will have to change, whether we like it or not.

GeckoLib 5.0 represents this change. As of 5.0, GeckoLib is compliant with Mojang's current rendering pipeline changes, and hopefully most future
ones as well.

## Mojang only does Entity RenderStates, why does GeckoLib do it for everything?
Mojang only does Entity RenderStates <i>for now</i>. Mojang <i>will</i> be moving <b><u>all</u></b> rendering to the RenderState
system in the near-future. This has already been confirmed.

GeckoLib moved all of its renderers at the same time so that users don't have to work with two different systems until then.

## This is more annoying to work with than before!
I agree.
It is much more convenient to just be given the object you're rendering so that you can draw information from it if and when
you need it, at your whim.\
This is an unfortunate necessity and inevitability, however, as we must meet Mojang's new standards, otherwise we will fail to work at all!

# How does it work?
GeckoLib uses an object called [GeoRenderState](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/renderer/base/GeoRenderState.java)
to hold all of its rendering data.\
It does this for all of its renderers, offering a consistent interface to work with regardless of what you're rendering.

The `GeoRenderState` is created before any rendering takes place, every render frame.\
At this stage, GeckoLib collects all the data it needs for rendering, and stores it in the `GeoRenderState` by mapping them to a [DataTicket](https://github.com/bernie-g/geckolib/blob/main/common/src/main/java/software/bernie/geckolib/constant/DataTickets.java).

## The GeoRenderState
### Contents
The GeoRenderState object contains a few methods for use:
#### [#addGeckolibData](https://github.com/bernie-g/geckolib/blob/999a39c6e9f9b70e8b52ba3aae6097f45e8125f0/common/src/main/java/software/bernie/geckolib/renderer/base/GeoRenderState.java#L26)
This method is used to add some data to the RenderState for rendering later along with its associated `DataTicket`.

Providing a `DataTicket` that has already been set on the `GeoRenderState` will overwrite the data that is already stored.

> [!WARNING]
> You should not be using this data outside the dedicated locations to store render data (detailed below)

#### [#getGeckolibData](https://github.com/bernie-g/geckolib/blob/999a39c6e9f9b70e8b52ba3aae6097f45e8125f0/common/src/main/java/software/bernie/geckolib/renderer/base/GeoRenderState.java#L43)
This method is used to retrieve data that has already been stored on the `GeoRenderState` previously.

Attempting to retrieve data that has not been stored previously will result in a crash. You are expected to either be in control of the data
you are retrieving; and/or check if it exists prior to retrieving it.

> [!NOTE]
> Data stored on the `GeoRenderState` may be null.

#### [#hasGeckolibData](https://github.com/bernie-g/geckolib/blob/999a39c6e9f9b70e8b52ba3aae6097f45e8125f0/common/src/main/java/software/bernie/geckolib/renderer/base/GeoRenderState.java#L31)
This method checks if some data has been saved to this `GeoRenderState`, regardless of whether the stored data is `null` or not.

This method should be used before `#getGeckolibData` if you don't know for sure the data has been set or not.

#### [#getOrDefaultGeckolibData](https://github.com/bernie-g/geckolib/blob/999a39c6e9f9b70e8b52ba3aae6097f45e8125f0/common/src/main/java/software/bernie/geckolib/renderer/base/GeoRenderState.java#L54)
This method returns the data that has already been stored on the `GeoRenderState`.
If no data has been stored via the given `DataTicket`, then it returns the provided fallback value instead.

> [!NOTE]
> Data stored on the `GeoRenderState` may be null.

### Default Handling
GeckoLib does some built-in processing for the RenderState that happens behind the scenes.\
This isn't critical for you to know as a user of GeckoLib, but it can be helpful to understand, either for general knowledge, or to
locate operational places in the code for debugging.

Natively, when a `GeoRenderer` is preparing for a render pass, it will first call `#fillRenderState`. This contains the base
functionality for collating all the data for the `GeoRenderState` before it gets passed to rendering.\
Due to the nature of rendering in Minecraft, each renderer may call this method from a different location or at a slightly different time.

From there, the renderer then calls a number of things:
1. `#captureDefaultRenderState` - Builtin GeoRenderState handling for GeckoLib. This is where each GeckoLib renderer adds its default data. You should not be using this.
2. `#addRenderData` - A method provided for users (you) to add or modify data specific to that renderer in the GeoRenderState for the render pass.
3. `GeoRenderLayer#addRenderData` - A method for each applied `GeoRenderLayer` to add data relevant for its operation.
4. Events/Callbacks - Platform specific events or callbacks, allowing for other mods to add/modify RenderState data.
5. `GeoModel#prepareForRenderPass` - A method provided for users (you) to add or modify data specific to that GeoMode in the GeoRenderState for the render pass.

> [!INFO]
> Some renderers (such as GeoEntityRenderer) may have a covariant type for its GeoRenderState, such as `EntityRenderState & GeoRenderState`
> This is for renderers where vanilla already uses a RenderState class, which GeckoLib patches into.

### Usage
There are effectively two ways to use RenderStates in GeckoLib:
1. Using DataTickets
2. Extending the default RenderState

#### Using DataTickets
The default (and recommended) way to use `GeoRenderStates` is to store and retrieve information from it via using `DataTickets`.\
The methods to do so are explained up above, in the [The GeoRenderState](#the-georenderstate) section.

Using this method allows for other mods/dependencies to interact with your data without needing to depend on your mod, and 
saves you from having to mess around with generic-type extension for your `GeoRenderState` type in your renderer.

#### Extending the default RenderState
Similarly to how Minecraft extends `EntityRenderState`, you can extend GeoRenderState (or its covariant type).\
This is done by simply creating another class that extends GeoRenderState or its covariant type class.

This allows you to use instance fields in that class rather than using the DataTicket system.\
There are two drawbacks to using this method however:

1. Dependent mods now have to classload your extending class to work with your data, rather than being able to do so by a simple DataTicket.
2. Your renderer may have to have a covariant generic type defined in order for the JVM to understand what type of object your RenderState is.

GeckoLib is quite efficient in its usage of DataTickets for RenderStates, however nothing is as efficient as direct field access.\
If you anticipate your renderer will be accessing/using your data excessively (such as a lot of on-screen objects simultaneously),
then there <i>may</i> be some performance benefit to extending the class and using fields.

# Covariant Types
Because GeckoLib tries to work natively with Minecraft's existing systems, some renderers use covariant types for their RenderStates.\
This means that the renderer uses a generic with <u>two</u> types, allowing the IDE to treat it as both, simultaneously.

<details>
<summary>Example</summary>

```java
public class GeoEntityRenderer<T extends Entity & GeoAnimatable, R extends EntityRenderState & GeoRenderState> extends EntityRenderer<T, R> implements GeoRenderer<T, Void, R> {}
```

This class uses two covariant types:
- T - `Entity & GeoAnimatable`
- R - `EntityRenderState & GeoRenderState`

This means that wherever a method provides an argument of type `R`, the object is both an `EntityRenderState` and a `GeoRenderState`.
</details>

When extending a class that uses covariant types, remember that your generic should <i>also</i> be covariant.

For example:
```java
public class ExampleEntityRenderer<R extends ExampleRenderState & GeoRenderState> extends GeoEntityRenderer<ExampleEntity, R> {}
```

This renderer uses a class called `ExampleRenderState`, that extends `EntityRenderState`. But because `GeoEntityRenderer` expects the RenderState to also be a `GeoRenderState`,
we have to tell it that it's actually both, by defining this generic type.