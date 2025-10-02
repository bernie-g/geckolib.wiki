Stateless Animations are an alternative to [AnimationController](https://github.com/bernie-g/geckolib/wiki/The-Animation-Controller-(Geckolib4))s for handling animations for GeckoLib animatables.

They exist for those who prefer to implement their animations in a way that doesn't 'force' you to use a singular point of entry for animations (the `AnimationController`). 
Ultimately it's a less efficient and less responsive method of handling animations, but it's still an option for those who prefer to handle it this way.
It doesn't offer any functional benefits over the controller-based approach, so it's mostly a personal preference.

# Usage
Instead of implementing the default animatable interface, implement its stateless equivalent.
E.G.
* `GeoEntity` -> `StatelessGeoEntity`
* `GeoBlockEntity` -> `StatelessGeoBlockEntity`
* `GeoItem` -> `StatelessGeoItem`

etc