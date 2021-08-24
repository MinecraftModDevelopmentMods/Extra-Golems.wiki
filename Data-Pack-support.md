# Introduction
Extra Golems for 1.17.1+ allows users to add golems using data packs and resource packs. Each golem is defined by 2 JSON files. By simply adding these 2 files, any golem your heart desires can appear in-game!

# Data file
The first file required for a golem is the JSON that defines its attributes and behavior (health, attack damage, building blocks, multitexture settings, AI, etc.)

This file is stored as `data/<mod_id>/golems/<material>.json`. __"golems" is plural here__ `<mod_id>` is a unique namespace for the golem. `<material>` is a block or material, but can be anything so long as the name is unique.

## Data format
Here is a list of all accepted values in the data file.
- `attributes` (Required): The attributes of the golem. See [Attributes](#attributes)
- `swim_ability` (Optional): How the golem interacts with water. Values are `"sink"` (the golem sinks in water), `"float"` (the golem floats in water), or `"swim"` (the golem swims in water). Defaults to `"sink"`.
- `glow` (Optional): Maximum light level provided by the golem. Values are `0`-`15`. Defaults to `0`.
- `power` (Optional): Maximum power level provided by the golem. Values are `0`-`15`. Defaults to `0`.
- `hidden` (Optional): Whether to omit the golem from the Extra Golems Guide Book. Defaults to `false`.
- `sound` (Optional): The sound played when the golem moves or attacks. Values are a sound resource location. Defaults to `"minecraft:block.stone.step"`.
- `blocks` (Required if not multitexture): The blocks or block tags that are used to build the golem. Accepts a list (or single entry) of resource locations. Block IDs are in the form `"mod:block_name"` and block tags are in the form `"#mod:tag_name"`
- `heal_items` (Optional): A map of items or item tags that can heal the golem, along with the percentage of health restored by each one. Accepts resource location and number pairs. Block IDs are in the form `"mod:block_name"` and block tags are in the form `"#mod:tag_name"`
- `multitexture` (Optional): The multiple textures settings of the golem. See [Multitexture data](#multitexture-data)
- `behavior` (Optional): The list of the golem's behaviors. See [Behavior](#behavior)

### Attributes
The attributes of the golem. Contains the following values:
- `health` (Optional): The maximum health of the golem. Defaults to `100.0`.
- `attack` (Optional): The attack damage dealt by the golem. Defaults to `15.0`.
- `attack_knockback` (Optional): The knockback strength of the golem. Defaults to `0.0`.
- `speed` (Optional): The movement speed of the golem. Defaults to `0.25`.
- `knockback_resistance` (Optional): The knockback resistance of the golem. Defaults to `0.4`.
- `armor` (Optional): The armor stat of the golem. Defaults to `0.0`
- `immune_to_fire` (Optional): Whether the golem is immune to fire damage. Defaults to `false`.
- `immune_to_explosions` (Optional): Whether the golem is immune to blast damage. Defaults to `false`.
- `hurt_by_fall` (Optional): Whether the golem takes damage when falling. Defaults to `false`.
- `hurt_by_water` (Optional): Whether the golem takes damage when in water or rain. Defaults to `false`.
- `hurt_by_heat` (Optional): Whether the golem takes damage when in warm biomes. Defaults to `false`.

### Multitexture data
When the `multitexture` value is added to a data file, the golem is able to change textures. This makes it easier to create golems that have identical stats and behavior but have different textures. Here are the values that are used:
- `texture_count` (Required): The number of textures
- `cycle` (Optional):  Whether the golem changes to the next texture when clicked on by the player. Defaults to `false`.
- `textures` (Required): A map of texture IDs, along with various settings associated with each one. Each value is in the form `"<texture_id>": <entry>`. See [Multitexture data entry](#multitexture-data-entry)

#### Multitexture data entry
Each multitexture entry specifies the following:
- `blocks` (Optional): The blocks or block tags that are associated with this texture. Accepts a list (or single entry) of resource locations. Block IDs are in the form `"mod:block_name"` and block tags are in the form `"#mod:tag_name"`
- `loot_table` (Optional): The loot table resource location to use when the golem with this texture is killed. If unspecified, the golem's main loot table is used. See (Loot table)[#loot-table].
- `light` (Optional): The light provided by the golem when it has this texture. Can only be used if `glow` was defined earlier to specify a maximum light level. Defaults to `0`.

#### Multitexture data example
```
TO DO
```

### Behavior

#### Behavior entry

#### Behavior example
```
TO DO
```

# Loot table


## Data format example
Here is a complete example of a valid golem data JSON.
```
TO DO
```

# Resource file
The second file required for a golem is the JSON that defines how it is rendered in-game (texture, vines, eyes, color, etc.)

This file is stored as `assets/<mod_id>/golem/<material>.json`. __"golem" is singular here__ `<mod_id>` is a unique namespace for the golem and must match the mod_id from the data file. `<material>` is a block or material and must match the material from the data file.

## Resource format

## Layer

### Multitexture resource

## Resource format example
Here is a complete example of a valid golem resource JSON.
```
TO DO
```