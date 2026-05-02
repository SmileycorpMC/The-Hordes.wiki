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

## hordes:level_nbt, hordes:player_nbt, hordes:entity_nbt

Nbt values search their associated nbt data structure for a specified value, in the above example `XpLevel` which corresponds to a player's current level.
`hordes:level_nbt` will search world data, `hordes:player_nbt` will search player nbt and `hordes:entity_nbt` will search entity nbt for spawn event functions, and player nbt otherwise.

Each nbt element in the compound structure should separated by `.` for defining large structures, and the value will search for any values, with the specified name or a compound with a matching value in a field called `Name`.

I'd recommend using an external program like [nbt explorer](https://github.com/jaquadro/NBTExplorer/releases) and/or the [minecraft wiki's nbt data pages](https://minecraft.fandom.com/wiki/NBT_format) to figure out which values you are trying to target.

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


## hordes:player_pos / hordes:entity_pos

Position values get the entity coordiate value on the specified axis.

`hordes:player_pos` gets the player's position, `hordes:entity_pos` gets the entities position for spawn entity events and the player's position otherwise.

It will get the entities's block position if the type `int` is used, or the entities's actual position if any decimal type is used.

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
			"value": "y"
		},
		"value2": 60
	}
}
```

</details>

## hordes:day (1.6.3+)

`hordes day` gets the current horde event day, this is not the same as the game day and only reflects the horde event's internal day counter. (Note this is usually synced to player playtime unless the hordeEventByPlayerTime option is set to false in the config)

The following example shows a comparison condition that will pass if the event day is 20.

<details>
<summary>Example</summary>

```
{
	"name": "hordes:comparison",
	"value": {
		"type": "int",
		"operation": "==",
		"value1": {
			"name": "hordes:day"
		},
		"value2": 20
	}
}
```

</details>


## hordes:spawn_table (1.6.3+)

`hordes:spawn_table` gets the current horde event spawntable name.

The following example shows a comparison condition that will pass if the current event is set to use the hordes:illagers table.

<details>
<summary>Example</summary>

```
{
	"name": "hordes:comparison",
	"value": {
		"type": "string",
		"operation": "==",
		"value1": {
			"name": "hordes:spawn_table"
		},
		"value2": "hordes:illagers"
	}
}
```

</details>


## hordes:get_variable (1.6.3+)

`hordes:get_variable` gets a variable that has been saved to the current executing event by the `hordes:set_variable` function.

<details>
<summary>Example</summary>

```
{
	"name": "hordes:comparison",
	"value": {
		"type": "int",
		"operation": "==",
		"value1": {
			"name": "hordes:get_variable",
			"value": "phase"
		},
		"value2": 3
	}
}
```

</details>

## hordes:weighted_random (1.5.0+)

`hordes:weighted_random` gets a random value from a set list using weighting, similar to how horde tables or vanilla loot tables work, higher numbers are more likely to get chosen.

<details>
<summary>Example</summary>

```
{
    "function": "hordes:set_spawntable",
    value": {
        "name": "hordes:weighted_random",
        "value": [
            {
                "value": "hordes:default",
                "weight": 5
            },
            {
                "value": "hordes:skeletons",
                "weight": 3
            },
            {
                "value": "hordes:illagers",
                "weight": 1
            }
        ]
    },
    "conditions": []
}
```

</details>