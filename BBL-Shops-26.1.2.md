## Shop

Adding shop recipes work like most other recipes. Simply define the item stack (can have components). Must have a but and sell price set to 0 to disable either one. tier is an optional field that can be used to lock the recipe behind a tier. Tiers can be granted via commands in this case you would need to do `/bblshops tier add benbenlaw tier_1`

```json
{
  "type": "shops:shop",
  "item": {
    "id": "minecraft:cobblestone"
  },
  "buy_price": 100,
  "sell_price": 60,
  "tier": "tier_2"
}
```

## Traders
BBL Shops also have the option of using traders. The trader field is added instead. This field is the block that the Trader entity has to be near to offer this trade. You must tag this block to the shops:shop_trader_blocks tag or it will not work. You can also use tiers here as well. Traders can be spawned via command `/summon shops:shop_trader`

```json
{
  "type": "shops:shop",
  "item": {
    "id": "minecraft:obsidian"
  },
  "buy_price": 100,
  "sell_price": 60,
  "trader": "minecraft:crafting_table"
}
```

The Traders can also have custom names these are defined inside a data map using the block and a list of names. Traders with custom names can also have custom textures. These textures are saved in assets/shops/entity/trader/borris.png. Use lowercase in place of uppercase in names here and _ instead of space eg a trader called Mr Graystone will be saved assets/shops/entity/trader/mr_graystone.png
```json
{
  "values": {
    "minecraft:crafting_table": [
      "Borris",
      "Claymore"
    ]
  }
}
```