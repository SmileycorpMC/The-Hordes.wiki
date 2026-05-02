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

## hordes:game_difficulty (1.5.0+)

`hordes:game_difficulty` is a condition that passes if the game difficulty is equal to the specified difficuly.

Acceped values are "easy", "medium", "hard" or numbers from 1-3 representing the same values in order.

The following examples are functionally identical:

<details>
<summary>Example1</summary> 

```
{
	"name": "hordes:game_difficulty",
	"value": "hard"
}
```

</details>

<details>
<summary>Example2</summary> 

```
{
	"name": "hordes:game_difficulty",
	"value": 3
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

## hordes:entity_type (1.5.0+)

`hordes:entity_type` will pass if the entity type of the event is equal to the specified entity type.

For Spawndata functions this will always be `minecraft:player` for Spawn Event functions this will be the registry name of the entity the horde is trying to spawn.

The below example will replace 10% of spawned piglins in the horde with piglin brutes.

<details>
<summary>Example</summary> 

```
{	
	"function": "hordes:set_entity_type",
	"value": "minecraft:piglin_brute",
	"conditions": [{
		"name": "hordes:entity_type",
		"value": "minecraft:piglin"
	},
	{
		"name": "hordes:random",
		"value": 0.1
	}]
}
```
</details>

## hordes:is_called (1.6.3+)

`hordes:is_called` will be true if the current script is being run via the `hordes:call_script` function and false otherwise.

The below example will exit the script early if it was not called from another script.

<details>
<summary>Example</summary> 

```
{	
	"function": "hordes:return",
	"conditions": {
		"name": "hordes:is_called",
		"value": false
	}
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

For more information on values check the values page, [here](Horde-Scripts-‐-Values).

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

`gamestages:gamestage` is mod integration with [Game Stages](https://www.curseforge.com/minecraft/mc-mods/game-stages) and will only work if Game Stages is installed, remove it from your scripts if it is not.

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
