Geckolib provides automatic glowing textures by using a built in renderlayer. For this to work the texture needs to be prepared

# Render Layer
The render layer for this is called [LayerGlowingAreasGoe](https://github.com/bernie-g/geckolib/blob/1.16/src/main/java/software/bernie/geckolib3/renderers/geo/layer/LayerGlowingAreasGeo.java). It takes in your renderer instance, a supplier that returns the current texture and another supplier that returns the current model id and additionally a function that returns the rendertype to use to render the glowing texture. The input parameter for that function is the id of the generated glowing texture.

To use the standard glowing texture you'd put in `RenderType::eyes` for the rendertype function.

Example usage: TBD

# Texture
The glowing texture automatically gets generated. For that to work the texture needs a .mceta file. In that file one needs to include a "glowsections" section. That section contains all areas that glow. Each area is defined by two corners. The coordinates are defined like pixel coordiantes, 0/0 defines the top left corner.

Example mcmeta file content for a standard biped texture:
```json
{
  "glowsections": {
    "sections": [
	  {
		"x1": 9,
		"y1": 12,
		"x2": 11,
		"y2": 13
	  },
	  {
		"x1": 13,
		"y1": 12,
		"x2": 15,
		"y2": 13
	  }
	]
  }
}
```

A mcmeta file can be edited with any text editor. It must be named exactly the same as the texture file it belongs to. 
For example for the texture "zombie.png", the accompanying mcmeta file would be named "zombie.png.mcmeta".