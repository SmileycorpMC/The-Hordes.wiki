Scripts are how the mod works out which type of horde to send on any given night. You can find them located at the `data/<identifier>/horde_scripts` folder in your datapack in version 1.2.X and at `data/<identifier>/horde_data/scripts` in 1.3.+ folder in your datapack.

You can have multiple scripts loaded in this folder and they will run sequentially in alphabetical order. Prior to 1.4.0 you could only have 1 function per file, now you can have multiple provided they are formatted in a json array format like the default script in 1.4.1+

<details>
<summary>Default Script 1.4.1+</summary>

```
[
    {
        "function": "hordes:set_spawntable",
        "value": [
            "hordes:default"
        ],
        "conditions": []
    },
    {
        "function": "hordes:multiple",
        "value": [
            {
                "function": "hordes:set_spawntable",
                "value": [
                    "hordes:drowned"
                ],
                "conditions": []
            },
            {
                "function": "hordes:set_spawn_type",
                "value": "prefer_water",
                "conditions": []
            }
        ],
        "conditions": [
            {
                "name": "hordes:biome",
                "value": "#minecraft:is_ocean"
            },
            {
                "name": "hordes:not",
                "value": {
                    "name": "hordes:biome",
                    "value": [
                        "minecraft:frozen_ocean",
                        "minecraft:deep_frozen_ocean"
                    ]
                }
            }
        ]
    }
]
```

</details>

**If your script has an error in it, or there are no script files, an error message will be printed in the latest.log file, as well as the hordes.log file and the table `hordes:fallback `, which only contains zombies wearing pumpkins will be loaded instead.**

The default script, shown below will load the default table every time the mod tries to start a horde event.

<details>
<summary>Default Script (Pre 1.4.1)</summary>

```
{
	"function": "hordes:set_spawntable",
	"value": [
		"hordes:default"
	],
	"conditions": []
}
```

</details>

This simply sets the table to `hordes:default`.


# Functions

Functions describe an operation that the mod will perform when trying to start a horde, or spawn horde waves.

## hordes:set_spawntable

<details>
<summary>Example</summary>

```
{
	"function": "hordes:set_spawntable",
	"value": [
		"hordes:skeletons",
                "hordes:illagers",
                "hordes:mixed_mobs"
	],
	"conditions": []
}
```
</details>

`hordes:set_spawntable` sets the table of mobs to use for spawning a horde event.

In the given example, there are several table, this means any time the mod starts an event and runs through this script, it will pick one of the listed tables, at random, with an equal chance for each.

## hordes:multiple (1.4.0+)

<details>
<summary>Example</summary>

```
{
	"function": "hordes:multiple",
	"value": [
		{
			"function": "hordes:set_spawntable",
			"value": [
				"hordes:drowned"
			],
			"conditions": []
		},
		{
			"function": "hordes:set_spawn_type",
			"value": "prefer_water",
			"conditions": []
		}
	],
	"conditions": [
		{
			"name": "hordes:biome",
			"value": "#minecraft:is_ocean"
		}
	]
}
```
</details>

`hordes:multiple` allows you to group multiple functions that will all trigger if the conditions are met, this works with `hordes:random` as well, so that all grouped functions are executed if the random condition passes.

## hordes:set_spawn_type (1.4.0+)

<details>
<summary>Example 1</summary>

```
{
	"function": "hordes:set_spawn_type",
	"value": "prefer_water",
	"conditions": []
}
```
</details>
<details>
<summary>Example 2</summary>

```
{
	"function": "hordes:set_spawn_type",
	"value": [
		"minecraft:sand"
	],
	"conditions": []
}
```
</details>
<details>
<summary>Example 3</summary>

```
{
	"function": "hordes:set_spawn_type",
	"value": [
		"minecraft:grass",
		"#minecraft:dirt"
	],
	"conditions": []
}
```
</details>

`hordes:set_spawn_type` sets which blocks horde mobs can spawn on. They won't always spawn on the allowed blocks, but the mod will try and prefer spawning on those blocks where possible.

There are two different types of spawn types, presets and custom. 

### Presets

Presets are formatted as in the first example and can be any of the following:

`avoid_fluids` entities will attempt to spawn mobs on blocks which are not fluids or fluidlogged, this is the default setting.

`prefer_water` entities will attempt to spawn mobs in water or on waterlogged blocks.

`prefer_lava` entities will attempt to spawn mobs in lava or on lavalogged blocks (if any mods use fluidstates to add them).

`ignore_water` entities will attempt to spawn mobs on non fluidlogged blocks, waterlogged blocks or in water, but not in other fluids.

`ignore_fluids` entities will bypass any spawn checking and attempt to spawn anywhere there is space.

### Custom

Custom spawn types are formatted as in example 2 and 3, they must be formatted as lists and can contain the registry name of any blocks, or any block tags entities should be able to spawn on.


## hordes:set_spawn_sound (1.4.0+)

<details>
<summary>Example</summary>

```
{
	"function": "hordes:set_spawn_sound",
	"value": "event.raid.horn",
	"conditions": []
}
```
</details>

`hordes:set_spawn_sound` sets the sound that plays each time a horde wave is spawned.

In the example above, it sets the spawn sound to the horn sound used in village raids.

## hordes:set_start_message / hordes:set_end_message (1.4.0+)

<details>
<summary>Example 1</summary>

```
{
	"function": "hordes:set_start_message",
	"value": "Raiders are coming to attack!",
	"conditions": []
}
```
</details>

<details>
<summary>Example 2</summary>

```
{
	"function": "hordes:set_end_message",
	"value": "message.hordes.illager.end",
	"conditions": []
}
```
</details>

`hordes:set_start_message` sets the text that is sent to players when a horde event starts, correspondingly `hordes:set_end_message` sets the text sent when a horde event ends.

Their value can either be text, or a translation key that corresponds to a value in a resource pack lang file.

## hordes:set_spawn_duration (1.4.0+)

<details>
<summary>Example</summary>

```
{
	"function": "hordes:set_spawn_duration",
	"value": 8000,
	"conditions": []
}
```
</details>

`hordes:set_spawn_duration` sets the length of a horde event in ticks.

In the example above, it sets the length to 8000 ticks (400 seconds) or 1/3 of a minecraft day.

## hordes:set_spawn_interval (1.4.0+)

<details>
<summary>Example</summary>

```
{
	"function": "hordes:set_spawn_interval",
	"value": 400,
	"conditions": []
}
```
</details>

`hordes:set_spawn_interval` sets how often waves spawn during a horde event.

In the example above, it sets the length to 400 ticks between spawns (20 seconds).

## hordes:set_spawn_amount (1.4.0+)

<details>
<summary>Example</summary>

```
{
	"function": "hordes:set_spawn_amount",
	"value": 20,
	"conditions": []
}
```
</details>

`hordes:set_spawn_amount` sets how many mobs spawn per wave. This bypasses the `hordeSpawnMultiplier` value in the config, but not the scaling down effect in multiplayer from `hordeMultiplayerScaling`.

## hordes:set_entity_speed (1.4.0+)

<details>
<summary>Example</summary>

```
{
	"function": "hordes:set_entity_speed",
	"value": 1.5,
	"conditions": []
}
```
</details>

`hordes:set_entity_speed` sets how quickly horde mobs move towards their tracked player.

# Conditions

Conditions are a set of comparisons, that will prevent a section of horde script from running if they are not met. Below is an example of a condition.

<details>
<summary>Example</summary>

```
{
	"function": "hordes:set_spawntable",
	"value": "hordes:mixed_mobs",
	"conditions": [{
		"name": "hordes:comparison",
		"value": {
			"type": "int",
		  	"operation": ">=",
		  	"value1": {
			  	"name": "hordes:player_nbt",
			  	"value": "XpLevel"
			},
		  	"value2": 15
		}
	}]
}
```

</details>

The above example will set the table to `hordes:mixed_mobs` if the player triggering the horde has 15 or more levels.

Conditions are usually comprised of two elements, `name` which is the name of the condition, which can be found below and value, which contains all the data related to the condition.

Below is a list of availiable conditions:

## hordes:biome
`hordes:biome` is a condition that simply passes if the player is in a specified biome.
It takes a biome's registry name in string format as a value.

The below condition will pass if the player is in a swamp biome.

<details>
<summary>Example 1</summary> 

```
{
	"name": "hordes:biome",
	"value": "minecraft:swamp"
}
```

</details>

**1.4.0+**
<details>
<summary>Example 2</summary>
 
```
{
	"name": "hordes:biome",
	"value": [
		"#minecraft:is_ocean",
		"#minecraft:is_river"
	]
}
```

</details>

<details>
<summary>Example 3</summary> 

```
{
	"name": "hordes:biome",
	"value": [
		"#minecraft:is_badlands",
		"minecraft:desert"
	]
}
```

</details>

As of version 1.4.0+ biome tags can be used and biome conditions support a list of more than one allowed biome, and will pass if a player is in any of the supplied biomes or a biome listed on any of the supplied tags, biomes and tags can be mixed and matched.

## hordes:day

`hordes:day` is a condition that pass if the current day is greater than the specified day in an integer format.

The below condition will pass if the current day count is greater than 30.

<details>
<summary>Example</summary> 

```
{
	"name": "hordes:day",
	"value": 30
}
```

</details>

## hordes:local_difficulty (1.4.0+)

`hordes:local_difficulty` is a condition that pass if the local difficulty multiplier of the current chunk is above the specified number.

This multiplier is listed as clamped regional difficulty on the minecraft wiki and [you can find more about it here.](https://minecraft.wiki/w/Difficulty#Clamped_regional_difficulty).

<details>
<summary>Example</summary> 

```
{
	"name": "hordes:local_difficulty",
	"value": 0.6
}
```

</details>

## hordes:random

`hordes:random` will only pass at a random chance equal to the specified decimal, with a value 1 or more being guaranteed.

It takes a floating point value.

The below condition will pass with a roughly 30% chance.


<details>
<summary>Example</summary> 

```
{
	"name": "hordes:random",
	"value": 0.3
}
```

</details>

## hordes:advancement (1.4.0+)

`hordes:advancement` will pass if a player triggering a horde event has a specific advancement.

The below example will pass if the player has the advancement for entering the nether.


<details>
<summary>Example</summary> 

```
{
	"name": "hordes:advancement",
	"value": "minecraft:nether/root"
}
```
</details>


## hordes:comparison
`hordes:comparison` is probably the most useful condition, with the largest potential use cases, however it is one of the most complicated to use. 
It takes two values and applying a specified comparison to them, if the comparison is true then the condition will pass.

<details>
<summary>Example</summary> 

```
{
	"name": "hordes:comparison",
	"value": {
		"type": "boolean",
		"operation": "==",
		"value1": {
			"name": "hordes:player_nbt",
			"value": "seenCredits"
		},
		"value2": true
	}
}
```

</details>

This example as explained in an above section passes if the player has jumped into the end portal after defeating the ender dragon.

Comparison values are far more complicated than other conditions, taking 4 parameters as part of their value, broken down into three categories.

Types, operations and values.

### Types

The available types are `byte`, `short` , `int` , `long` , `float` , `double` , `string`, `boolean`.

The most commonly applicable types are `int` which represents any whole number, `float` which represents most decimal numbers, `string`, which represents any text and `boolean` which is simply just true or false.

Only `string` values need to be surrounded by quoutation marks `"`.

The other types are mostly applicable to nbt values, and should use the type specified by that nbt value.

### Operations

Operations specify the type of comparison to use on the specified values.

`==` or equals checks if both values are the same.

`!=` or not equals, checks if both values are different.

Both of the above operations can be used for every data type, however those below are only for numbers `byte`, `short`, `int`, `long`, `float` and `double`.

`<` or less than checks if value1 is less than value2.

`>` or greater than checks if value1 is greater than value2.

`<=` or less than or equal checks if value1 is less than value2, or if both values are the same.

`>=` or greater than or equal checks if value1 is greater than value2, or if both values are the same.

### Values

Values are potentially the most complicated parts of comparison conditions and have several forms.

The first type of value is a static value, which is a value that doesn't change and is specified in the condition.

In the following example value2 is a static value.

<details>
<summary>Example</summary>

```
{
	"name": "hordes:comparison",
	"value": {
		"type": "int",
		"operation": ">=",
		"value1": {
			"name": "hordes:player_nbt",
			"value": "XpLevel"
		},
		"value2": 15
	}
}
```

</details>

The next type of value is an nbt value, which will search the specified nbt data structure for a specified value, in the above example `XpLevel` which corresponds to a player's current level.

There are two types of nbt values available `hordes:player_nbt` which will search for values in the current player and `hordes:level_nbt`, which will search for values in the current world.

Each nbt element in the compound structure should separated by `.` for defining large structures, and the value will search for any values, with the specified name or a compound with a matching value in a field called `Name`.

I'd recommend using an external program like [nbt explorer](https://github.com/jaquadro/NBTExplorer/releases) and/or the [minecraft wiki's nbt data pages](https://minecraft.fandom.com/wiki/NBT_format) to figure out which values you are trying to target.

The final type of value is `hordes:player_pos`, which gets the player's coordinate on a specified axis.

It will get the player's block position if the type `int` is used, or the player's actual position if any decimal type is used.

The following example shows a comparison condition that will pass if a player is below y 60.

<details>
<summary>Example</summary>

```
{
	"name": "hordes:comparison",
	"value": {
		"type": "int",
		"operation": "<",
		"value1": {
			"name": "hordes:player_pos",
			"value": "Y"
		},
		"value2": 60
	}
}
```

</details>

## hordes:not (1.4.0+)

`hordes:not` inverts the value of a supplied condition, meaning the check will pass if the passed condition fails, and the check will fail if the supplied condition passes.

<details>
<summary>Example</summary>

```
{
	"function": "hordes:set_spawntable",
	"value": "hordes:mixed_mobs",
	"conditions": {
		"name": "hordes:not",
		"value": {
			"name": "hordes:biome",
			"value": [
				"#minecraft:is_ocean",
				"#minecraft:is_river"
			]
		}
	}
}
```

</details>

## Logical Conditions hordes:and, hordes:nand, hordes:or, hordes:nor and hordes:xor

There are several logical conditions `hordes:and`, `hordes:nand`, `hordes:or`, `hordes:nor` and `hordes:xor`, these take a list of other conditions and apply those conditions with the specified logical operation.

<details>
<summary>Example</summary>

```
{
	"function": "hordes:set_spawntable",
	"value": "hordes:mixed_mobs",
	"conditions": {
		"name": "hordes:or",
		"value": [{
			"name": "hordes:comparison",
			"value": {
				"type": "int",
				"operation": ">=",
				"value1": {
					"name": "hordes:player_nbt",
					"value": "XpLevel"
				},
				"value2": 15
			}
		}, {
			"name": "hordes:biome",
			"value": "minecraft:swamp"
		}]
	}
}
```
</details>

## gamestages:gamestage (1.4.0+)

`gamestages:gamestage` is mod integration with [Game Stages](https://www.curseforge.com/minecraft/mc-mods/game-stages) and will only work if Game Stages is installed, remove ir from your scripts if it is not.

It will trigger if a player triggering a horde even has the specified game stage.

The below example will pass if the player has the gamestage `"hard_mode"`.

<details>
<summary>Example</summary> 

```
{
	"name": "gamestages:gamestage",
	"value": "hard_mode"
}
```

</details>
