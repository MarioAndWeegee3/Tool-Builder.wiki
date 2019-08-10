# Weight
Weight is a system for Armor that affects your movement speed.
## Weights
* Very Light (-1) - Increases movement speed. Unused by default, but there if a mod wants to use it.
* Light (0) - Leaves movement speed alone.
* Medium (1) - Slows you down a little.
* Heavy (2) - Slows you down more than Medium.
## Configuration
* Weight can be disabled
* You can configure the weight for all vanilla and modded armor (except Tool Builder)
* If an armor material is not in the config, it will have weight Light
* You can configure the multipliers that each weight applies to your movement speed. The number here is _subtracted_ from 1 to get the final speed multiplier. That is why Very Light is negative and the rest are positive.

## Using the Weight system in your mod
Rather than adding your Armor Material to the config, you can also add Tool Builder as a dependency.
### Adding a weight
* In your Armor Materials enum/class (the one that implements `ArmorMaterial`), also implement `ArmorWeight`
* In the `getWeight` method, return one of a few values: `ArmorWeight.VERY_LIGHT`, `ArmorWeight.LIGHT`, `ArmorWeight.MEDIUM`, or `ArmorWeight.HEAVY`. These values are ints, but they are the only valid weights.

That's it! In-game, you should see a tooltip on the Armor Item that says "Weight: " then the weight you set.