Most of the features of ReworkedMetals can be tweaked in the config file

## Crafting config

- `ingotsRequireTwoOre`: When enabled, crafting an ingot will require two chunks of raw ore (default: true). Set this to false to only require one raw ore per ingot.
- `consistentNetheriteCrafting`: Makes netherite tools and armor craftable the same way as other tools and armor (default: true). Set this to false to re-enable the vanilla crafting with the smithing table.
- `requireCampfireForSmeltery`: When enabled, crafting a smeltery will require a campfire and a block of clay (defaul: true). Set this to false to make it equal to the vanilla furnace recipe.
- `requireCoalForCampfire`: When set to false, the campfire crafting recipe will not require coal/charcoal (default: false). Set this to true to reset the vanilla recipe.
- `disableDiamondsCrafting`: When enable, disables the crafting recipes for diamond tools (default: true). Set this to false to make diamond tools craftable.

## World generation config

- `tinOreGenEnabled`, `tungstenOreGenEnabled`: Enables/Disables natural generation of ores.
- `tinOreMinHeight`, `tungstenOreMinHeight`: Minimum height at which ores generate.
- `tinOreMaxHeight`, `tungstenOreMaxHeight`: Maximum height at which ores generate.
- `tinOreVeinSize`, `tungstenOreVeinSize`: Maximum size of a single vein of ores.
- `tinOreAttempts`, `tungstenOreAttempts`: Number of generation attempts per chunk.