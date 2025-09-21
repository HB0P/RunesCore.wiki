Runes Core does not add any runes by default, so a datapack is needed to add runes

Some [pre-made datapacks](https://github.com/HB0P/RunesCore/wiki/List-of-Existing-Datapacks) exist for vanilla runes, but for modded runes (or for custom vanilla runes) you'll need to make your own

## Defining Runes
Each rune is defined in its own json file, located at `data/<namespace>/runescore/rune/<id>.json`

The file name is the id of the rune, used to reference the rune (for example from loot tables or the `removes_runes` field)

The json file has the following fields:

`size` (optional, default `0`): The size of the rune, i.e. the number of rune slots it will take up when applied

`enchantments` (required): A dictionary whose keys are item tags, and whose values are a dictionary of enchantment levels

`removes_runes` (optional): A list of rune ids (or a single rune id) which will be removed when this rune is applied

`removes_enchantments` (optional): A list of enchantment ids (or a single enchantment id), all runes containing this enchantment will be removed when this rune is applied

### Example Rune
```json
// data/example/runescore/rune/example.json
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

The loot function has the following fields:

`rune` (required): The id of the rune to apply, as defined above

`set_name` (optional, default `true`): Whether to set the name of the rune

`set_model` (optional, default `true`): Whether to set the model of the rune

If you want to add runes to existing vanilla loot tables, you may use one of these mods

[Loot Modifier](https://modrinth.com/mod/loot-modifier) | [Loot Table Modifier](https://modrinth.com/mod/loot-table-modifier) | [Lootify](https://modrinth.com/mod/lootify)

### Example Loot Table
```json
// data/example/loot_table/gives_rune.json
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
              "rune": "example:example_rune",
              "set_model": false
            }
          ]
        }
      ],
      "rolls": 1
    }
  ]
}
```

## Rune Capacity
Items do not have a rune capacity by default, meaning an unlimited number of runes can be applied

Rune capacity is modified using the `runescore:rune_capacity` component, which is an integer

This component can be modified in any of the normal ways, but it is recommended to make use of one of the following default component modification mods to change it

[Item Components](https://modrinth.com/mod/item-components) | [Default Components](https://modrinth.com/mod/default-components) | [Defaulted](https://modrinth.com/mod/defaulted)

### Example Rune Capacity Modification

The following example uses the Item Components mod, but the structure is similar for the other mods

The file is located at `data/<namespace>/item_components/<name>.json`, where name can be anything

```json
// data/example/item_components/capacity_20.json
{
  "targets": [
    "#minecraft:enchantable/sword",
    "#minecraft:enchantable/axe"
  ],
  "components": {
    "runescore:rune_capacity": 20
  }
}
```