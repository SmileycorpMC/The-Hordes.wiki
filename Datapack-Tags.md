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
		"hordes:drowned_player",
		"hordes:husk_player"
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

## Infection Immune Wearables 1.3.2 - 1.4.0

**This feature has been depricated as of 1.5.0 and replaced with the infection immunity table**

The infection immune wearables can be found at `data/hordes/tags/items/infection_immune_wearables.json`.

When an entity wears a full set of armour with this tag they cannot be infected.

The list can contain the registry name of any item, or an entity tag as defined by the tag format.

By default this tag is empty.

This tag may be removed for a better more dynamic system in future, similar to the immunity items system.

## Husk Player Spawn Biomes (1.3.2 for Minecraft 1.20.1+)

The husk player spawn biomes tag can be found at `data/hordes/tags/worldgen/biome/husk_player_spawn_biomes.json`.

It contains a list of all biomes that husk players replace zombie players when spawned in.

The list can contain the registry name of any biome, or a biome tag as defined by the tag format.

By default it contains deserts, savannas and badlands.

<details>
<summary>Default</summary>

```
{
  "values": [
	"minecraft:desert",
	"#minecraft:is_savanna",
	"#minecraft:is_badlands"
  ]
}
```

</details>

