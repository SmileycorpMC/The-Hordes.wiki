WIP Check back here, coming soon for conditions.

For the hordes to work correctly, you must have a valid horde script file.

Note: Do not delete the default table, even if you do not use it, your game will crash if there is an error with your scripts/tables and you do not have a bacup default table.

Script files are located in /data/hordes/scripts and table files are located in /tables/hordes/tables,

either in a datapack or in the hordes folder of the config directory

Four example tables exist in the config tables folder.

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

Random table scripts - this script will pick a random one of the listed tables to spawn, these tables are provided with the mod by default as examples.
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
