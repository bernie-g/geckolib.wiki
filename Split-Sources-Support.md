By default, GeckoLib is built to safely encapsulate all of its code in one place, preventing the need to spread your code across different classes for a single usage.

However on environments which are built using split-sources (in which the client sources are in a completely isolated sourceset from the common sources), this poses a problem because the client code GeckoLib uses to render doesn't exist in the common sourceset.

This only really affects Items and Armour, and so this page will cover how to handle split sources for these object types.