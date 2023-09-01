# Horde Scripts (Datapack support)

Scripts are how the mod works out which type of horde to send on any given night. You can find them located at the `data/<identifier>/horde_scripts` folder in your datapack.

You can have multiple scripts loaded in this folder and they will run sequantially in alphabetical order, with 1 allowed function per file.

If your script has an error in it, or there are no script files, an error message will be printed in your latest.log and the table `hordes:default ` will be loaded instead.

The default script, shown below will load the default table every time the mod tries to start a horde event.

<details>
<summary>Default Script</summary>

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

As you may notice the default table is contained in an array, you can place multiple tables in this array:

<details>
<summary>Example</summary>

```
{
	"function": "hordes:set_spawntable",
	"value": [
		"hordes:skeletons",
                "hordes:pillagers",
                "hordes:mixed_mobs"
	],
	"conditions": []
}
```
</details>

In the given example, any time the mod starts an event it will pick one of the listed tables at random, with an equal chance of each.

# Functions

Functions describe an operation that the mod will perform when trying to start a horde, or spawn horde waves,
at the moment the only applicable function is `hordes:set_spawntable`, which will set the spawn table that will be used in a spawned horde event.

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
<summary>Example</summary> 

```
{
	"name": "hordes:biome",
	"value": "minecraft:swamp"
}
```

</details>

This does not currently support tags, but will in future, so check the mod changelog when updating, or back here if you wnat to use tags here.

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

NOTE: as of the moment this condition is currently bugged and will be fixed in the next update you can check [here](https://github.com/SmileycorpMC/The-Hordes/blob/1.18/src/main/java/net/smileycorp/hordes/common/hordeevent/data/conditions/RandomCondition.java) for the current logic, but the above behaviour will be corrected in future, and this message removed.


## hordes:comparison
`hordes:comparison` is probably the most useful condition, with the largest potential use cases, however it is one of the most complicated to use. 
It takes two values and applying a specified comparison to them, if the comparison is true then the condition will pass.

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

This example as explained in an above section passes if the player's level is 15 or more.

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

## Logical Conditions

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


