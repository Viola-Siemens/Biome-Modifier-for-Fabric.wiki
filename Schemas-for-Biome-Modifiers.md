# Location

Datapack developers should put all biome modifiers (with format `*.json`) on `data/<modid>/biome_modifiers/` directory. With this mod, all biome modifiers will be applied on each biome.

```
+  Datapack.zip / Mod.jar
|---+  assets
|   \--- ...
|
|---+  data
|   |---+  modid
|   |   |---+  biome_modifiers   <---- HERE ####
|   |   |   |---.  name1.json
|   |   |   \---.  name2.json
|   |   |---+  dimension_modifiers
|   |   |   |---.  name1.json
|   |   |   \---.  name2.json
|   |   |---+  noise_generator_modifiers
|   |   |   |---.  name1.json
|   \   \   \---.  name2.json
|
|---.  pack.mcmeta
\---.  pack.png
```

# Json Format

```json
{
  "type": "<modifier type>",
  "biomes": "<registry name of a single biome/list of registry names of biomes/a tag of biomes>",
  "priority": priority,
  "<other keys...>": "<other values...>"
}
```

Example:

```json
{
  "type": "biome_modifier:add_features",
  "biomes": "#minecraft:is_plains",
  "priority": 1024,
  "features": [
    "emeraldcraft:wild_cabbage",
    "emeraldcraft:wild_chili"
  ],
  "step": "vegetal_decoration"
}
```

Schema:

| Field | Type | Default | Range |
|-------|------|---------|-------|
| type | string | (N/A) | Must be a registered biome modifier type |
| biomes | string / list of strings | (N/A) | Must be a registered biome, a list of registered biomes, or a biome tag |
| priority | integer | 1000 | -2147483648 ≤ priority ≤ 2147483647 |

# Different Biome Modifier Types

We provide 18 different types of biome modifiers:

#### none

This type allows developers to replace other biome modifiers in other datapacks.

```json
{
  "type": "biome_modifier:none"
}
```

No extra field is needed.

#### add_features

This biome modifier adds all placed features mentioned in `features` field to target biomes.

If any placed feature is missing from the registry, an error will be logged (won't crash the game with safe mode).

```json
{
  "type": "biome_modifier:add_features",
  "biomes": "<registry name(s) of biomes>",
  "features": "<registry name of a single feature/list of registry names of features>",
  "step": "<step of decoration generation>"
}
```

| Field | Type | Default | Range |
|-------|------|---------|-------|
| features | string / list of strings | (N/A) | Must be a registered placed feature, or a list of registered placed features |
| step | string | (N/A) | See net.minecraft.world.level.levelgen.GenerationStep$Decoration |

#### remove_features

This biome modifier removes all placed features mentioned in `features` field from target biomes.

If any placed feature is missing from the target biomes, a warning will be logged and won't crash the game.

If any placed feature is missing from the registry, an error will be logged (won't crash the game with safe mode).

```json
{
  "type": "biome_modifier:remove_features",
  "biomes": "<registry name(s) of biomes>",
  "features": "<registry name of a single feature/list of registry names of features>",
  "step": "<step of decoration generation>"
}
```

| Field | Type | Default | Range |
|-------|------|---------|-------|
| features | string / list of strings | (N/A) | Must be a registered placed feature, or a list of registered placed features |
| step | string | (N/A) | See net.minecraft.world.level.levelgen.GenerationStep$Decoration |

#### add_spawns

This biome modifier adds all entity spawns mentioned in `spawns` field to target biomes.

If any entity type is missing from the registry, an error will be logged (won't crash the game with safe mode).

```json
{
  "type": "biome_modifier:add_spawns",
  "biomes": "<registry name(s) of biomes>",
  "spawners": [
    {
      "type": "<registry name of a single entity type>",
      "weight": weight,
      "minCount": minCount,
      "maxCount": maxCount
    }
    //If you only add one spawner, you can also replace the list with the only object.
  ]
}
```

| Field | Type | Default | Range |
|-------|------|---------|-------|
| spawners | object / list of objects | (N/A) | Must be a spawner or a list of spawners |
| spawners > type | string | (N/A) | Must be a registered entity type |
| spawners > minCount | integer | (N/A) | 1 ≤ minCount ≤ 2147483647 |
| spawners > maxCount | integer | (N/A) | 1 ≤ maxCount ≤ 2147483647 |

#### remove_spawns

This biome modifier removes all entity spawns mentioned in `entity_types` field from target biomes.

If any entity type is missing from the target biomes, a warning will be logged and won't crash the game.

If any entity type is missing from the registry, an error will be logged (won't crash the game with safe mode).

```json
{
  "type": "biome_modifier:remove_spawns",
  "biomes": "<registry name(s) of biomes>",
  "entity_types": [
    "<registry name of a single entity type>"
    //If you only remove one spawner, you can also replace the list with the only string.
  ]
}
```

| Field | Type | Default | Range |
|-------|------|---------|-------|
| entity_types | string / list of strings | (N/A) | Must be a registered entity type or a list of registered entity types |

#### add_spawn_costs

This biome modifier adds all entity spawns mentioned in `spawn_costs` field to target biomes.

Unlikely to `biome_modifier:add_spawns`, this modifier adds spawns to spawn costs (aka. spawn potential, spawn density).

If any entity type is missing from the registry, an error will be logged (won't crash the game with safe mode).

```json
{
  "type": "biome_modifier:add_spawn_costs",
  "biomes": "<registry name(s) of biomes>",
  "spawn_costs": {
    "<registry name of a single entity type>": {
      "charge": charge,
      "energy_budget": energy_budget
    }
  }
}
```

| Field | Type | Default | Range |
|-------|------|---------|-------|
| spawn_costs | object | (N/A) | Must be a spawn cost map |
| spawn_costs > <key> | string | (N/A) | Must be a registered entity type |
| spawn_costs > charge | double | (N/A) | Double float number |
| spawn_costs > energy_budget | double | (N/A) | Double float number |

#### remove_spawn_costs

This biome modifier removes all entity spawns mentioned in `entity_types` field from target biomes.

Unlikely to `biome_modifier:remove_spawns`, this modifier removes spawns to spawn costs (aka. spawn potential, spawn density).

If any entity type is missing from the target biomes, a warning will be logged and won't crash the game.

If any entity type is missing from the registry, an error will be logged (won't crash the game with safe mode).

```json
{
  "type": "biome_modifier:remove_spawn_costs",
  "biomes": "<registry name(s) of biomes>",
  "entity_types": [
    "<registry name of a single entity type>"
    //If you only remove one spawner, you can also replace the list with the only string.
  ]
}
```

| Field | Type | Default | Range |
|-------|------|---------|-------|
| entity_types | string / list of strings | (N/A) | Must be a registered entity type or a list of registered entity types |

#### add_carvers

This biome modifier adds all carvers mentioned in `carvers` field to target biomes.

If any carver is missing from the registry, an error will be logged (won't crash the game with safe mode).

```json
{
  "type": "biome_modifier:add_carvers",
  "biomes": "<registry name(s) of biomes>",
  "carvers": "<registry name of a single carver/list of registry names of carvers>",
  "step": "<step of carver generation>"
}
```

| Field | Type | Default | Range |
|-------|------|---------|-------|
| carvers | string / list of strings | (N/A) | Must be a registered configured world carver, or a list of registered configured world carvers |
| step | string | (N/A) | See net.minecraft.world.level.levelgen.GenerationStep$Carving |

#### remove_carvers

This biome modifier removes all carvers mentioned in `carvers` field from target biomes.

If any carver is missing from the target biomes, a warning will be logged and won't crash the game.

If any carver is missing from the registry, an error will be logged (won't crash the game with safe mode).

```json
{
  "type": "biome_modifier:remove_carvers",
  "biomes": "<registry name(s) of biomes>",
  "carvers": "<registry name of a single carver/list of registry names of carvers>",
  "step": "<step of carver generation>"
}
```

| Field | Type | Default | Range |
|-------|------|---------|-------|
| carvers | string / list of strings | (N/A) | Must be a registered configured world carver, or a list of registered configured world carvers |
| step | string | (N/A) | See net.minecraft.world.level.levelgen.GenerationStep$Carving |

#### creature_spawn_probability

This biome modifier changes probability of creature spawn from target biomes.

`creature_spawn_probability` should be a float value between 0 (inclusive) and 1 (exclusive).

```json
{
  "type": "biome_modifier:creature_spawn_probability",
  "biomes": "<registry name(s) of biomes>",
  "creature_spawn_probability": probability
}
```

| Field | Type | Default | Range |
|-------|------|---------|-------|
| creature_spawn_probability | float | (N/A) | 0 ≤ probability < 1 |

#### downfall

This biome modifier changes downfall of target biomes, which only affects grass and foliage color.

`downfall` should be a float value.

```json
{
  "type": "biome_modifier:downfall",
  "biomes": "<registry name(s) of biomes>",
  "downfall": downfall
}
```

| Field | Type | Default | Range |
|-------|------|---------|-------|
| downfall | float | (N/A) | Float value |

#### temperature

This biome modifier changes temperature of target biomes, which only affects grass and foliage color.

`temperature` should be a float value.

```json
{
  "type": "biome_modifier:temperature",
  "biomes": "<registry name(s) of biomes>",
  "temperature": temperature
}
```

| Field | Type | Default | Range |
|-------|------|---------|-------|
| temperature | float | (N/A) | Float value |

#### precipitation

This biome modifier changes whether target biomes has precipitation or not.

`has_precipitation` should be a boolean value.

```json
{
  "type": "biome_modifier:precipitation",
  "biomes": "<registry name(s) of biomes>",
  "has_precipitation": has_precipitation
}
```

| Field | Type | Default | Range |
|-------|------|---------|-------|
| has_precipitation | boolean | (N/A) | true / false |

#### fog_color & sky_color & water_color & water_fog_color

This biome modifier changes whether target biomes has precipitation or not.

`color` should be an integer value between 0 (inclusive) and 16777216 (exclusive), or an object like `{"r": r, "g": g, "b", b}`, where `r` and `g` and `b` are integers between 0 (inclusive) and 256 (exclusive).

```json
{
  "type": "biome_modifier:[fog_color/sky_color/water_color/water_fog_color]",
  "biomes": "<registry name(s) of biomes>",
  "color": color
}
```

| Field | Type | Default | Range |
|-------|------|---------|-------|
| color | integer or object | (N/A) | if integer, 0 ≤ probability ≤ 16777215 |
| color > r | integer | (N/A) | 0 ≤ r ≤ 255 |
| color > g | integer | (N/A) | 0 ≤ g ≤ 255 |
| color > b | integer | (N/A) | 0 ≤ b ≤ 255 |

#### temperature_adjustment

This biome modifier changes whether target biomes has precipitation or not.

`color` should be an integer value between 0 (inclusive) and 16777216 (exclusive), or an object like `{"r": r, "g": g, "b", b}`, where `r` and `g` and `b` are integers between 0 (inclusive) and 256 (exclusive).

```json
{
  "type": "biome_modifier:temperature_adjustment",
  "biomes": "<registry name(s) of biomes>",
  "temperature_modifier": temperature_modifier
}
```

| Field | Type | Default | Range |
|-------|------|---------|-------|
| temperature_modifier | boolean | (N/A) | none / frozen |