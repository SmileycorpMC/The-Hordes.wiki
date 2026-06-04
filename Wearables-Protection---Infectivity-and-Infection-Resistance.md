# Infectivity and Infection Resistance

When an entity tries to infect another entity there is a configured infection chance between that serves as the entities infectivity attribute stat, this applies against the defending entity’s configured infection resistance stat, which is configured either in the mod config for players or the [infection conversions list](https://github.com/SmileycorpMC/The-Hordes/wiki/Infection-Conversions-(Datapack-support)) for non players, both between 0 and 1.

This is calculated using the formula `final_infection_chance = attacker_infectivity * (1 - defender_infection_resistance)`

So for the default values for a zombie and a player, a zombie by default has an infectivity of `0.75` or 75% infection chance, and players have an infection resistance of `0.25` or 25% resistance, passing this through the formula we get `final_infection_chance = 0.75 * (1 - 0.25)` which works out as `0.75 * 0.75 = 0.5625` roughly 56% a infection chance. 

# Wearables Protection 

The Wearables protection list adds infection resistance attribute modifier to items in the same way that they by default have armour or armour toughness modifiers, which modify the entities` configured resistance stat.

he default file can be found at `data/<identifier>/horde_data/wearables_protection.json` in your datapack.

Below are the settings for the default datapack:

<details>
<summary>Default Wearables Protection</summary>

```
[
	{
		"item": "minecraft:leather_boots",
		"protection": 0.05,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:leather_leggings",
		"protection": 0.05,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:leather_chestplate",
		"protection": 0.05,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:leather_helmet",
		"protection": 0.05,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:chainmail_boots",
		"protection": 0.05,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:chainmail_leggings",
		"protection": 0.05,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:chainmail_chestplate",
		"protection": 0.05,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:chainmail_helmet",
		"protection": 0.05,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:iron_boots",
		"protection": 0.1,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:iron_leggings",
		"protection": 0.1,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:iron_chestplate",
		"protection": 0.1,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:iron_helmet",
		"protection": 0.1,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:golden_boots",
		"protection": 0.1,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:golden_leggings",
		"protection": 0.1,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:golden_chestplate",
		"protection": 0.1,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:golden_helmet",
		"protection": 0.1,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:diamond_boots",
		"protection": 0.15,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:diamond_leggings",
		"protection": 0.15,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:diamond_chestplate",
		"protection": 0.15,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:diamond_helmet",
		"protection": 0.15,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:netherite_boots",
		"protection": 0.2,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:netherite_leggings",
		"protection": 0.2,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:netherite_chestplate",
		"protection": 0.2,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:netherite_helmet",
		"protection": 0.2,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:turtle_helmet",
		"protection": 0.2,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:leather_horse_armor",
		"protection": 0.3,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:iron_horse_armor",
		"protection": 0.4,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:golden_horse_armor",
		"protection": 0.4,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:diamond_horse_armor",
		"protection": 0.5,
		"operation": "add_multiplied_total"
	},
	{
		"item": "minecraft:wolf_armor",
		"protection": 1,
		"operation": "add_value"
	}
]
```
</details>

Immunity wearables are configured via datapack, and have three properties:

### Item

`item` is the registry name of the item you wish to give give protection from infection.

### Protection

`protection` is the amount armour protects by, which corresponds to the value of the modifier applied by wearing the armour, corresponding to a protection percentage, for example `0.1` would be 10%.

### Operation

`operation` defines the mode in which the attribute modifier is applied to the base attribute value.

There are three types of attribute modifier operations you can apply here: 
| Operation            	| Description                                                                                                                                                                                                                                                                                                                                                                                                                                  	|
|----------------------	|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| add_value            	| Adds the flat value to the attribute in the formula `total = base + amount₁ + amount₂ + ... + amountₙ`<br><br>For example for a player with base resistance `0.25` and if an armour set had a resistance of `0.1` and operation of `add_value`,<br>the final resistance would be `0.25 + 0.1 = 0.35` for one piece, `0.25 + 0.1 + 0.1 = 0.45` for two pieces and so on.                                                                      	|
| add_multiplied_base  	| Adds an additive multiplier to the attribute in the formula `total = base * (1 + amount₁ + amount₂ + ... + amountₙ)`<br><br>For example for a player with base resistance `0.25` and if an armour set had a resistance of `0.1` and operation of `add_multiplied_base`,<br>the final resistance would be `0.25 * ( 1 + 0.1) = 0.275` for one piece, `0.25 * (1 + 0.1 + 0.1) = 0.3` for two pieces and so on.                                 	|
| add_multiplied_total 	| Adds an multiplicative multiplier to the attribute in the formula `total = base * (1 + amount₁) * (1 + amount₂) * ... * (1 + amountₙ)`<br><br>For example for a player with base resistance `0.25` and if iron armour has it's default values with a resistance of `0.1` and operation of `add_multiplied_total`,<br>the final resistance would be `0.25 * 1.1 = 0.275` for one piece, `0.25 * 1.1 * 1.1 = 0.3025` for two pieces and so on. 	|

Attribute modifiers are applied in the order `add_value`, `add_multiply_base`, then finally `add_multiplied_total`, In the formula:

`total_value = (base + added_value₁ + ... + added_valueₙ) * (1 + multiplied_base₁ + ... + multiplied_baseₙ) * (1 + multiplied_total₁) * ... * (1 + multiplied_totalₙ)`