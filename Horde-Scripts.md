# Horde Scripts (Datapack support)

Scripts are how the mod works out which type of horde to send on any given night. You can find them located at the `data/<identifier>/horde_scripts` folder in your datapack.

If your script has an error in it, or there are no script files, an error message will be printed in your latest.log and the table `hordes:default ` will be loaded instead.

The default script, shown below will load the default table every time the mod tries to start a horde event.

Default Script
```
{
	"function": "hordes:set_spawntable",
	"value": [
		"hordes:default"
	],
	"conditions": []
}
```

This simply sets the table to `hordes:default`.

As you may notice the default table is contained in an array, you can place multiple tables in this array

```
{
	"function": "hordes:set_spawntable",
	"value": [`
		"hordes:skeletons",
                "hordes:pillagers",
                "hordes:mixed_mobs"
	],
	"conditions": []
}
```

## Functions

Functions describe an operation that the mod will perform when trying to start a horde, or spawn horde waves,
at the moment the only applicable function is `hordes:set_spawntable`, which will set the spawn table that will be used in a spawned horde event.

## Conditions

Conditions are a set of comparisons, that will prevent a section of horde script from running if they are not met. Below is an example of a condition.
```
{
	"function": "hordes:set_spawntable",
	"value": [
		"hordes:mixed_mobs"
	],
	"conditions": [{
		"name": "hordes:comparison",
		"value": {
			"type": "int",
		  	"operation": ">=",
		  	"value1": {
			  	"name": "player_nbt",
			  	"value": "XpLevel"
			},
		  	"value2": 15
		}
	}]
}
```

The above example will set the table to `hordes:mixed_mobs` if the player triggering the horde has 15 or more levels.

Below is a list of availiable conditions:

### hordes:comparison
`hordes:comparison` is probably the most useful condition, with the largest potential use cases, simply taking two values and applying the specified comparison to them, if the comparison is true then the condition will pass.
