## Introduction
Infection entities and infection cures both follow the [tag format](https://minecraft.fandom.com/wiki/Tag).

and are located in the `data/hordes/tags` folder.

## Infection Entities

The infection entities tag can be found at `data/hordes/tags/entity_types/infection_entities.json`.

It contains a list of all entities, which can cause the infection effect when damaging other mobs.

The list can contain the registry name of any living entity, or an entity tag as defined by the tag format.

By default it contains all vanilla zombie mobs.

<details>
<summary>Default</summary>

```
{
	"replace": false,
	"values": [
		"minecraft:zombie",
		"minecraft:zombie_villager",
		"minecraft:husk",
		"minecraft:drowned",
		"minecraft:zombie_horse",
		"minecraft:zombified_piglin",
		"minecraft:zoglin",
		"hordes:zombie_player",
		"hordes:drowned_player"
	]
}
```

</details>

## Infection Cures

The infection cures tag can be found at `data/hordes/tags/items/infection_cures.json`.

It contains a list of all items, which when used cure the user or targeted entity of the infection effect.

The list can contain the registry name of any item, or an entity tag as defined by the tag format.

By default it contains both types of golden apple.

<details>
<summary>Default</summary>

```
{
  "replace": false,
  "values": [
    "minecraft:golden_apple",
    "minecraft:enchanted_golden_apple"
  ]
}
```

</details>


