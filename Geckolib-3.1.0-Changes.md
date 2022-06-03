# Upgrading from GeckoLib 3.0.0 to 3.1.0

The most significant difference when upgrading to 3.1.0 is that model method names were changed due to issues with Fabric Mojmappings and more uniformity for the method names. These names will carry over to Geckolib 4, which is why we choose to do so now with 1.19+

- Model class names renamed.
 
  - `getModelLocation` -> `getModelResource`
  - `getTextureLocation` -> `getTextureResource`
  - `getAnimationFileLocation` -> `getAnimationResource`