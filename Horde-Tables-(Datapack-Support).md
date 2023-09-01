Horde tables can be found in the `data/<identifier>/tables` folder.

Horde tables can be loaded via horde scripts, or specified as an argument if the horde is started via a command.


Note: it's recommended not to edit the default table, and instead to add your own table and specify that in the horde script, as if there is an error, the mod will attempt to load the default table as a failsafe, and crash if it contains errors.

An additional failsafe table will be included in future to prevent this issue.

There are four examples provided in the mod by default:

<details>
<summary>hordes:default</summary>

```
[
	"minecraft:zombie-35-0-20",
	"minecraft:zombie_villager-1-0-20",
	"minecraft:zombie_horse-3-20-40",
	"minecraft:husk-40-20-40",
	"minecraft:drowned{HandItems:[{id:trident,Count:1}]}-3-30-40",
	"minecraft:zoglin-3-40-40",
	"minecraft:zombified_piglin-10-40-0",
	"minecraft:husk-25-50-0",
	"minecraft:zoglin{Passengers:[{id:drowned,HandItems:[{id:trident,Count:1}]}]}3-50-0",
	"minecraft:zombie_horse{Passengers:[{id:drowned,HandItems:[{id:trident,Count:1}]}]}3-50-0"
]
```

</details>

<details>
<summary>hordes:skeletons</summary>

```
[
	"minecraft:skeleton-10-0-20",
	{
		"entity": "minecraft:skeleton",
		"weight": 20,
		"first_day": 0,
		"last_day": 30,
		"nbt": "{HandItems:[{id:stone_sword,Count:1}]}"
	},
	{
		"entity": "minecraft:skeleton_horse",
		"weight": 5,
		"first_day": 20,
		"last_day": 50,
		"nbt": "{Passengers:[{id:skeleton,HandItems:[{id:bow,Count:1b}]}]}"
	},
	"minecraft:stray-10-20-0",
	"minecraft:wither_skeleton-10-40-0",
	{
		"entity": "minecraft:skeleton_horse",
		"weight": 5,
		"first_day": 40,
		"last_day": 0,
		"nbt": "{Passengers:[{id:stray,HandItems:[{id:bow,Count:1b}]}]}"
	}
]
```

</details>

<details>
<summary>hordes:illagers</summary>

```
[
	{
		"entity": "minecraft:pillager",
		"weight": 15,
		"first_day": 0,
		"last_day": 0
	},
	{
		"entity": "minecraft:vindicator",
		"weight": 10,
		"first_day": 0,
		"last_day": 0
	},
	{
		"entity": "minecraft:witch",
		"weight": 5,
		"first_day": 20,
		"last_day": 0
	},
	{
		"entity": "minecraft:ravager",
		"weight": 5,
		"first_day": 30,
		"last_day": 40
	},
	{
		"entity": "minecraft:evoker",
		"weight": 3,
		"first_day": 40,
		"last_day": 40
	},
	{
		"entity": "minecraft:illusioner",
		"weight": 5,
		"first_day": 50,
		"last_day": 0
	},
	{
		"entity": "minecraft:ravager",
		"weight": 3,
		"first_day": 50,
		"last_day": 0,
		"nbt": "{Passengers:[{id:evoker}]}"
	},
	{
		"entity": "minecraft:ravager",
		"weight": 5,
		"first_day": 50,
		"last_day": 0,
		"nbt": "{Passengers:[{id:pillager}]}"
	}
]
```

</details>

<details>
<summary>hordes:mixed_mobs</summary>

```
[
	"minecraft:zombie-20-0-20",
	"minecraft:skeleton-10-20-30",
	"minecraft:spider-15-20-30",
	"minecraft:creeper-5-30-30",
	"minecraft:husk-20-30-50",
	"minecraft:stray-10-40-50",
	"minecraft:cave_spider-10-40-50",
	"minecraft:witch-5-40-50",
	"minecraft:pillager-10-40-50",
	"minecraft:zombified_piglin-10-40-50",
	{
		"entity": "minecraft:zombie_horse",
		"weight": 3,
		"first_day": 40,
		"last_day": 50,
		"nbt": "{Passengers:[{id:creeper}]}"
	},
	"minecraft:wither_skeleton-10-50-0",
	"minecraft:phantom-5-50-50",
	"minecraft:vindicator-10-50-50",
	"minecraft:zoglin-5-40-40",
	"minecraft:ravager-5-50-50",
	"minecraft:evoker-5-50-50",
	"minecraft:piglin_brute-10-60-0",
	{
		"entity": "minecraft:cave_spider",
		"weight": 15,
		"first_day": 60,
		"last_day": 0,
		"nbt": "{Passengers:[{id:stray,HandItems:[{id:bow,Count:1b}]}]}"
	},
	{
		"entity": "minecraft:zombie_horse",
		"weight": 5,
		"first_day": 60,
		"last_day": 0,
		"nbt": "{Passengers:[{id:drowned,HandItems:[{id:trident,Count:1b}]}]}"
	},
	{
		"entity": "minecraft:ravager",
		"weight": 3,
		"first_day": 60,
		"last_day": 0,
		"nbt": "{Passengers:[{id:evoker}]}"
	},
	{
		"entity": "minecraft:phantom",
		"weight": 3,
		"first_day": 60,
		"last_day": 0,
		"nbt": "{Passengers:[{id:creeper,powered:1}]}"
	}
]
```

</details>


