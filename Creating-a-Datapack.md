Runes Core does not add any runes by default, so a datapack is needed to add runes

Some [pre-made datapacks](https://github.com/HB0P/RunesCore/wiki/List-of-Existing-Datapacks) exist for vanilla runes, but for modded runes (or for custom vanilla runes) you'll need to make your own

## Defining Runes
Each rune is defined in its own json file, located at `data/<namespace>/runescore/rune/<id>.json`

The file name is the id of the rune, used to reference the rune (for example from loot tables or the `removes_runes` field)

The json file has the following fields:

`size` (optional, default 0): The size of the rune, i.e. the number of rune slots it will take up when applied

`enchantments` (required): A dictionary whose keys are item tags, and whose values are a dictionary of enchantment levels

`removes_runes` (optional): A list of rune ids (or a single rune id) which will be removed when this rune is applied

`removes_enchantments` (optional): A list of enchantment ids (or a single enchantment id), all runes containing this enchantment will be removed when this rune is applied

### Example Rune File
```
{
  "size": 4,
  "enchantments": {
    "#minecraft:enchantable/sword": {
      "minecraft:sharpness": 3,
      "minecraft:sweeping_edge": 1
    },
    "#minecraft:enchantable/bow": {
      "minecraft:power": 3
    }
  },
  "removes_runes": "example:example_rune",
  "removes_enchantments": [
    "minecraft:smite",
    "minecraft:bane_of_arthropods"
  ]
}
```

## Loot Tables
Runes can be easily added to loot tables using the `runescore:set_rune` loot function

This function has a single parameter, `rune`, which is the id of the rune to apply, as defined above

### Example Loot Table
```
{
  "pools": [
    {
      "entries": [
        {
          "type": "minecraft:item",
          "name": "runescore:rune",
          "functions": [
            {
              "function": "runescore:set_rune",
              "rune": "example:example_rune"
            }
          ]
        }
      ],
      "rolls": 1
    }
  ]
}
```