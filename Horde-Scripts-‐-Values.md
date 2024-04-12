# Values

Values are potentially the most complicated parts of horde scripts and have several forms.

They can be used anywhere where a "value" property is expected, this also applies for the "value1" and "value2" expected by "hordes:comparison" conditions and some of the below values.

## Static Values

The first type of value is a static value, which is a value that doesn't change and is specified in the condition.

Static values are used most of the time when a function or condition is expecting a value

In the below example `"hordes:default"` is a static value.

<details>
<summary>Example 1</summary>

```
{
	"function": "hordes:set_spawntable",
	"value": "hordes:default"
	"conditions": []
}
```

</details>

In the following example 15 is a static value.

<details>
<summary>Example 2</summary>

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

## NBT Values

The next type of value is an nbt value, which will search the specified nbt data structure for a specified value, in the above example `XpLevel` which corresponds to a player's current level.

There are two types of nbt values available `hordes:player_nbt` which will search for values in the current player and `hordes:level_nbt`, which will search for values in the current world.

Each nbt element in the compound structure should separated by `.` for defining large structures, and the value will search for any values, with the specified name or a compound with a matching value in a field called `Name`.

I'd recommend using an external program like [nbt explorer](https://github.com/jaquadro/NBTExplorer/releases) and/or the [minecraft wiki's nbt data pages](https://minecraft.fandom.com/wiki/NBT_format) to figure out which values you are trying to target.

## Position Values

The final type of value is `hordes:player_pos`, which gets the player's coordinate on a specified axis.

It will get the player's block position if the type `int` is used, or the player's actual position if any decimal type is used.

The following example shows a comparison condition that will pass if a player is below y 60.