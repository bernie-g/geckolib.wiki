# Upgrading from GeckoLib 3.0.0

## Small Changes

- Model class names renamed.
 
  - `AnimatedGeoModel` -> `GeoModelType`
  - `getModelLocation` -> `getModelResource`
  - `getTextureLocation` -> `getTextureResource`
  - `getAnimationFileLocation` -> `getAnimationResource`

- Predicates moved to model class instead of entity now. 
- Entities no longer need to implement `IAnimatable`.