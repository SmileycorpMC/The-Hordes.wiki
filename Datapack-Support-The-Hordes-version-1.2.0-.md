## Introduction
The hordes version 1.2.0+ now uses datapacks to configure various parts, either by editing the default datapack located at `config/hordes/data` in your current minecraft folder, or adding your own to your world.

## Script Files
WIP Check back here, coming soon for conditions.

For the hordes to work correctly, you must have a valid horde script file.

Note: Do not delete the default table, even if you do not use it, your game will crash if there is an error with your scripts/tables and you do not have a bacup default table.

Script files are located in /data/hordes/scripts and table files are located in /tables/hordes/tables in a datapack.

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
