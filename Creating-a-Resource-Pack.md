If you want custom names and textures for each of your new runes (highly recommended), you will need to create a resource pack alongside your datapack

It is recommended to [create a datapack](https://github.com/HB0P/RunesCore/wiki/Creating-a-Datapack) before creating a resource pack

Your resource pack **must** have the same namespace as your datapack

## Translations

Runes are automatically given an item name component with the translation key 

`item.<namespace>.rune.<identifier>`

These translations should be added to your `assets/<namespace>/lang/en_us.json` (or other language) file

## Rune Models

Runes are automatically given an item model component referencing `assets/<namespace>/items/<identifier>.json`

This should be an items model, see https://minecraft.wiki/w/Items_model_definition

You will also need an item model in `assets/<namespace>/models/item`, and a texture in `assets/<namespace>/textures/item`