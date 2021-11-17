If you are planning to play with other mods you may need to add more smelting recipes with a datapack.  
I recommend to use [OpenLoader](https://www.curseforge.com/minecraft/mc-mods/open-loader) for it.

Here is an example of how recipes can be added.

Place this file at the `data/<namespace>/recipes/custom_recipe.json`. Replace `<namespace>` with the name of your modpack.

```
{
  "type": "reworkedmetals:smelting",
  "ingredients": [
    {
      "item": "minecraft:dirt"
    },
    {
      "item": "minecraft:dirt"
    },
    {
      "item": "minecraft:deepslate"
    }
  ],
  "result": {
    "item": "minecraft:diamond"
  },
  "experience": 1,
  "smelting_time": 200,
  "stations": [
    "smeltery",
    "furnace",
    "blast_furnace",
    "kiln"
  ]
}
```

In the example above, the recipe added will allow you to smelt two blocks of dirt and a block of deepslate to create a diamond.

The `experience` value is the amount of experience given. `smelting_time` is the number of game ticks it takes to smelt. The `stations` array may contain the values `smeltery`, `furnace`, `blast_furnace` and `kiln`, this will determine in which furnaces the item can be smelted.