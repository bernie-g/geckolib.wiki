New to GeckoLib4 is the ability to animate the textures that your GeoAnimatable objects use. This includes **all** GeckoLib object types such as entities, blocks, items, etc.

NOTE: GeckoLib animated textures are currently not compatible with GeckoLib [emissive textures](https://github.com/bernie-g/geckolib/wiki/Emissive-Textures-(Geckolib4)).

# Usage
GeckoLib automatically handles animated textures for you so long as you have your file set up properly.

To make your texture animated, you set it up the exact same way you do for [animated block or item textures](https://minecraft.wiki/w/Resource_pack#Animation) in vanilla Minecraft.

## Steps
1. Make a text file in your texture folder (where your animated texture is), and name it <texturename>.png.mcmeta

> E.G:
> * Texture: zombie.png
> * New File: zombie.png.mcmeta
2. In it, put the following:
```
{
  "animation": {
    
  }
}
```

You can set/add additional properties in that animation block to adjust your animation, see the wiki page linked above for more info.

3. Make your animated texture png. See vanilla examples such as fire or water to see how it is formatted.

That's it!
Use that texture for your GeoAnimatable, and it'll be handled automatically.

GeckoLib supports all standard .mcmeta properties in its texture animations.