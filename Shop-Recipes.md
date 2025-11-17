Below is an example of a normal book that can be used as a catalog. When placed inside the Shop block will allow the player to buy and sell using there balance. ItemStack is used as the catalog allows for data components to be used 

These files go inside data/namespace/catalogs

```js
{
  "catalog": { 
    "id": "submerged:catalog_simple_blocks" 
  },
  "entries": [
    { "stack": { "id": "minecraft:cobblestone", "count": 32 }, "price": 2, "mode": "player_buys"  },
    { "stack": { "id": "minecraft:gravel", "count": 32 }, "price": 4, "mode": "player_buys"  },
    { "stack": { "id": "minecraft:sand", "count": 32 }, "price": 6, "mode": "player_buys"  },
    { "stack": { "id": "minecraft:dirt", "count": 32 }, "price": 4, "mode": "player_buys"  },
    { "stack": { "id": "minecraft:granite", "count": 32 }, "price": 8, "mode": "player_buys"  },
    { "stack": { "id": "minecraft:andesite", "count": 32 }, "price": 8, "mode": "player_buys"  },
    { "stack": { "id": "minecraft:diorite", "count": 32 }, "price": 8, "mode": "player_buys"  },

    { "stack": { "id": "minecraft:diamond", "count": 1}, "price": 2, "mode": "player_sells"  },
  ]
}```
