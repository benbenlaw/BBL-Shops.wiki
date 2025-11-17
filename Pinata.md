Pinatas will break after a random range of hits, main color is the color of the flare item used to summon the pinata. loot table is the Loot Table that will be run when the pinata is broken, can use any loot table example uses gravel block. The model is the model file that is chosen to be applied to the pinata. By default the mod has 10 models named "shops:1" through "shops:10". Custom models that follow the same model as the pinatas can be used and most be stored in assets/modid/textures/entity/pinata/name.png in the json this will be entered as "modid:name". 

Any json pinata will generate an item called pinata flare used to summon the pinata 

These files go inside data/namespace/pinatas

```js
{
  "main_color": "#FF342118",
  "loot_table": "minecraft:blocks/gravel",
  "model": "shops:7"
}
```