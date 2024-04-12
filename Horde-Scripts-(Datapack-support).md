Scripts are how the mod works out which type of horde to send on any given night. You can find them located at the `data/<identifier>/horde_scripts` folder in your datapack in version 1.2.X and at `data/<identifier>/horde_data/scripts` in 1.3.+ folder in your datapack.

You can have multiple scripts loaded in this folder and they will run sequentially in alphabetical order. Prior to 1.4.0 you could only have 1 function per file, now you can have multiple provided they are formatted in a json array format like the default script in 1.4.1+

<details>
<summary>Default Script 1.5.0+</summary>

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

There are two types of functions [Spawndata](https://github.com/SmileycorpMC/The-Hordes/wiki/Horde-Scripts-%E2%80%90-Spawndata-Functions) and [Spawn Event](https://github.com/SmileycorpMC/The-Hordes/wiki/Horde-Scripts-%E2%80%90-Spawn-Event-Functions), these cannot be used in the same script files as each other  and trigger at different times.

In addition there is the generic function `hordes:multiple` which can be used with either.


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
