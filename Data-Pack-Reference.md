Siegeworks reads these files from server datapacks:

| Data | Path | `formatVersion` |
| --- | --- | --- |
| [Engine profiles](#engine-profiles) | `data/<namespace>/definitions/siege_engines/` | 2 |
| [Projectile profiles](#projectile-profiles) | `data/<namespace>/definitions/projectile_physics/` | 2 |
| [Block materials](#block-materials) | `data/<namespace>/definitions/block_materials/` | 2 |
| [Incendiary pots](#incendiary-pots) | `data/siegeworks/definitions/pot_fillings/incendiary.json` | 2 |
| [Blueprints](#blueprints) | `data/<namespace>/blueprints/` | 3, an [Axiomata format](https://github.com/mess1re/axiomata/wiki/Blueprint-Data) |

These formats do not depend on the game version or the mod loader: the same file works on every build of Siegeworks. `formatVersion` is optional, but if present it must match the table. Unknown and misspelt fields are rejected rather than silently ignored, and the server log names the file, the pack and the field.

A datapack file with the same namespace and path replaces the bundled one whole; fields are not merged, so copy the original from the mod jar and edit the copy. A datapack always ranks above the files inside mod jars, on every loader. This applies to the files above. Recipes, tags and loot tables of Siegeworks items are loaded by the game itself; some loaders place mod data above world datapacks, and there a world datapack cannot replace them.

## Engine profiles

Path:

```text
data/<namespace>/definitions/siege_engines/<engine_id>.json
```

To override a built-in engine, use the `siegeworks` namespace and its entity ID, such as `culverin.json`.

```json
{
  "formatVersion": 2,
  "maxHealth": 70.0,
  "baseDamage": 78.0,
  "muzzleVelocity": 300.0,
  "accuracyMultiplier": 0.07,
  "scattershot": {
    "capacity": 12,
    "minPellets": 1,
    "maxPellets": 12,
    "pelletsPerLoadedItemMin": 2,
    "pelletsPerLoadedItemMax": 3,
    "spreadDegrees": 5.5,
    "baseDamagePerPellet": 47.3
  }
}
```

| Field | Meaning |
| --- | --- |
| `maxHealth` | Engine durability. If omitted, the entity type's registered value is used. |
| `baseDamage` | Base direct-hit damage before projectile and speed multipliers. |
| `muzzleVelocity` | Launch speed in m/s. Adjustable tension multiplies it. |
| `accuracyMultiplier` | Launch inaccuracy. |
| `scattershot` | Capacity, pellet count, spread and base damage for supported grapeshot loads. |

An optional `damageConfig` determines what can damage the machine. Its `entityDamageSources`, `itemDamageSources` and `damageTypeSources` maps check an exact ID before `*`. `entityDamageMultipliers` scales damage from accepted entity types.

Movement and loading timings remain in [Server Configuration](Server-Configuration).

## Projectile profiles

Path:

```text
data/<namespace>/definitions/projectile_physics/<profile_id>.json
```

Example: `data/siegeworks/definitions/projectile_physics/tower_crossbow_bolt_projectile.json`:

```json
{
  "formatVersion": 2,
  "mass": 0.5,
  "dragCoefficient": 1.5,
  "diameter": 0.03,
  "hardness": 3.0,
  "entity": {
    "damage": 1.35,
    "armorPiercing": 0.75,
    "structure": 0.7
  }
}
```

| Field | Meaning |
| --- | --- |
| `mass` | Projectile mass in kg; must be greater than zero. |
| `diameter` | Diameter in metres; must be greater than zero. If omitted, the projectile entity's width is used. |
| `dragCoefficient` | Dimensionless air-drag coefficient. This is not the old per-tick `drag` value. |
| `hardness` | Maximum block projectile resistance it can penetrate; also affects projectile shattering. |
| `motor.thrust` | Rocket thrust in newtons. |
| `motor.burnTime` | Motor burn time in seconds. Both motor values must be greater than zero. |
| `entity.damage` | Multiplier on the engine's base direct-hit damage. |
| `entity.armorPiercing` | Armour mitigation bypass, from 0 to 1. |
| `entity.structure` | Share of direct-hit damage applied to a siege engine. |
| `shock.radius` | Reference area-damage radius in blocks; scales with impact speed. |
| `shock.damage` | Area-damage multiplier on the engine's base damage; also scales with speed. |
| `blast.energy` | Chemical energy added at impact, in joules. |
| `fire.radius` | Fire-placement radius in blocks. |
| `fire.chance` | Fire-placement probability near the centre, from 0 to 1. |

Omitting `motor`, `shock`, `blast` or `fire` disables that effect. Non-negative fields cannot contain negative or non-finite values.

Most profile IDs match projectile entity IDs. Alternate payloads share an entity type but use these separate profiles:

| Payload | Profile ID |
| --- | --- |
| Jung-singijeon | `siegeworks:explosive_singijeon` |
| Stone Grapeshot | `siegeworks:stone_scattershot` |
| Mangonel incendiary pot | `siegeworks:mangonel_fire_projectile` |
| Trebuchet incendiary pot | `siegeworks:trebuchet_fire_projectile` |

These are profile IDs, not inventory item IDs. So-singijeon items use `siegeworks:so_singijeon`; Jung-singijeon items use `siegeworks:jung_singijeon`.

Projectile profiles are sent to clients when they join and after a successful reload. Clients do not need a separate copy of the server's datapack to use its flight profiles.

## Block materials

Path:

```text
data/<namespace>/definitions/block_materials/<rule_id>.json
```

The file name identifies a rule, not a block. Each rule selects either one `block` or one `tag`, never both, and supplies at least one material value.

```json
{
  "formatVersion": 2,
  "block": "minecraft:stone_bricks",
  "strength": 16700000.0,
  "drag": 625.0,
  "fractureEnergy": 80000.0,
  "projectileResistance": 6.0
}
```

| Field | Meaning |
| --- | --- |
| `strength` | Material penetration strength in pascals. |
| `drag` | Material's inertial penetration resistance in kg/m³, not air drag. |
| `fractureEnergy` | Energy needed to fracture a cubic metre of solid material, in J/m³. Overrides the server's stone-based default for matching blocks. |
| `projectileResistance` | Resistance compared with projectile `hardness`. Defaults to the block's vanilla blast resistance. |
| `priority` | Integer rule priority. Required explicitly for tag rules. |

Write a tag rule's target with `#` in front, as everywhere else in Siegeworks data: `"tag": "#minecraft:stone_bricks"`. The bare id is accepted too.

Exact block rules take precedence over tag rules. Within each group, higher priority wins; equal priorities are ordered by rule ID. Only the first matching rule is used. Omitted material fields use the built-in calculation, not another rule's values.

`strength`, `drag` and `fractureEnergy` must be finite and greater than zero. `projectileResistance` may be zero. Collision volume and porosity still scale the material values. Unbreakable and `siegeworks:projectile_proof` blocks remain protected.

## Incendiary pots

What goes into an incendiary pot and what each ingredient does is set by `data/siegeworks/definitions/pot_fillings/incendiary.json`. A datapack file at the same path replaces it whole. The bundled file:

```json
{
  "formatVersion": 2,
  "base": { "minecraft:charcoal": 1, "minecraft:honeycomb": 1 },
  "baseBurst": { "fireRadius": 5.0, "fireChance": 0.7, "burnSeconds": 8 },
  "additives": {
    "minecraft:charcoal": { "fireRadius": 1.5 },
    "minecraft:honeycomb": { "burnSeconds": 2 },
    "minecraft:blaze_powder": { "fireChance": 0.075 },
    "minecraft:gunpowder": { "blastEnergy": 20000 }
  },
  "additiveSlots": 6,
  "maxOfAKind": 3,
  "wick": "minecraft:string"
}
```

A pot is filled in order: first every `base` ingredient, then up to `additiveSlots` additives, at most `maxOfAKind` of each, then the `wick`, which seals it. A pot without its base does not burn; it only shatters.

| Field | Required | Meaning |
| --- | --- | --- |
| `base` | yes | Ingredients a pot needs before anything else, with counts. |
| `baseBurst` | yes | What a pot with only its base does when it bursts. |
| `additives` | no | Each additive and what one of it adds to the burst. |
| `additiveSlots` | no | How many additives a pot holds. Default `6`. |
| `maxOfAKind` | no | How many of one additive a pot holds. Default `3`. |
| `wick` | no | The item that seals a pot. Default `minecraft:string`. |

Burst values, in `baseBurst` and in each additive; any left out are `0`:

| Value | Meaning |
| --- | --- |
| `fireRadius` | How far round the burst the ground catches fire, in blocks. Creatures within it burn too. |
| `fireChance` | Share of that ground set alight, 0 to 1. The total is capped at 1. |
| `burnSeconds` | How long creatures caught by the burst burn. |
| `blastEnergy` | Explosive energy in joules, as in projectile `blast.energy`. An explosive singijeon carries 30000. |

Ingredient keys are item ids, or item tag ids with `#` in front, such as `"#minecraft:coals"`. An additive may add several values at once, for example `{ "fireRadius": 1.0, "blastEnergy": 5000 }`.

Pots remember the items put in them, not their effect, so a changed profile applies to pots already filled. When a pot is loaded, items the profile no longer accepts are removed from it. The fuse length is a server setting, `[rules.incendiary].fuseTicks`. The profile is sent to clients, so tooltips and pot messages follow it.

## Reloading and updating from beta.5

Run `/reload` after editing a datapack. Errors name the resource and source pack in the server log. If a catalog already has a working snapshot, an invalid reload keeps that snapshot. At world startup, a valid lower-priority profile can replace an invalid override; if no valid fallback exists, the world cannot start until the profile is fixed.

Bundled profiles come from the new mod jar and need no manual conversion. Custom beta.5 profiles must be converted:

- replace engine `projectileSpeed` with `muzzleVelocity`, choosing a launch speed in m/s;
- replace projectile `drag` with `dragCoefficient` and `diameter`; the old fractional drag is not a drag coefficient;
- move `armorPiercing` and `entityDamageMultiplier` to `entity.armorPiercing` and `entity.damage`;
- move `shockRadius` and `shockDamageMultiplier` to `shock.radius` and `shock.damage`;
- replace explosion-strength fields with `blast.energy` in joules;
- remove `penetration`, `impactFuse`, `blockCostMultiplier`, `blockDamageMultiplier`, `energyLossMultiplier` and the old `shrapnel*` fields. Penetration and fracture now use physical projectile and material values.

There is no one-to-one conversion for the old penetration, block-damage and explosion multipliers. Start from the current built-in profile and adjust the new values.

## Blueprints

Each machine is built from a blueprint at `data/siegeworks/blueprints/<machine>.json`. The format is described in [Axiomata's Blueprint Data](https://github.com/mess1re/axiomata/wiki/Blueprint-Data).

To change a machine's cost, put a file with the same path in a datapack. It replaces the bundled file completely, so copy the original from the mod jar and edit the copy. For example, a mantlet whose frame takes oak logs only:

```json
{
  "formatVersion": 3,
  "result": { "item": "siegeworks:mantlet_spawner", "entity": "siegeworks:mantlet" },
  "returns": { "#minecraft:logs": "minecraft:oak_log", "#minecraft:planks": "minecraft:oak_planks" },
  "stages": [
    { "section": "wheels", "hits": 6,
      "materials": { "siegeworks:wheel": 2, "minecraft:iron_ingot": 2, "#minecraft:logs": 1 } },
    { "section": "base_stage_1", "hits": 18,
      "materials": { "minecraft:oak_log": 12, "#minecraft:planks": 16, "minecraft:iron_nugget": 27 } },
    { "section": "base_stage_2", "hits": 10,
      "materials": { "#minecraft:logs": 4, "siegeworks:rope": 4 } },
    { "section": "base_stage_3", "hits": 16,
      "materials": { "#minecraft:logs": 8, "#minecraft:planks": 12, "minecraft:iron_nugget": 18, "siegeworks:rope": 8 } }
  ]
}
```

Keep every stage and its `section` name. Sections are parts of the machine's model, in this order:

| Blueprint | Sections |
| --- | --- |
| `siegeworks:arcballista` | `wheels`, `frame`, `mechanism` |
| `siegeworks:tower_crossbow` | `base_stage_1`, `base_stage_2`, `mechanism` |
| `siegeworks:battering_ram` | `wheels_1`, `wheels_2`, `base_stage_1`, `base_stage_2`, `base_stage_3`, `ram` |
| `siegeworks:serpentine` | `wheels`, `base_stage_1`, `base_stage_2`, `barrel` |
| `siegeworks:culverin` | `wheels`, `base_stage_1`, `base_stage_2`, `barrel` |
| `siegeworks:hwacha` | `wheels`, `base_stage_1`, `base_stage_2` |
| `siegeworks:catapult` | `wheels_1`, `wheels_2`, `base_stage_1`, `base_stage_2`, `catapult` |
| `siegeworks:mantlet` | `wheels`, `base_stage_1`, `base_stage_2`, `base_stage_3` |
| `siegeworks:mons_meg` | `wheels_1`, `wheels_2`, `base`, `barrel` |
| `siegeworks:siege_ladder` | `baza`, `section_1`, `section_2`, `section_3`, `section_4` |
| `siegeworks:siege_tower` | `wheels_1`, `wheels_2`, `wheels_3`, `base_stage_1`, `base_stage_2`, `base_stage_3`, `base_stage_4`, `base_stage_5`, `base_stage_6`, `base_stage_7`, `mechanism`, `descent` |
| `siegeworks:trebuchet` | `base_stage_1`, `base_stage_2`, `base_stage_3`, `mechanism_stage_1`, `mechanism_stage_2` |

Materials and `hits` may change freely. Repair and dismantling costs follow the blueprint, so they change with it; a material given as a tag counts there as the first item of the tag.

The siege ladder is started from the crafted ladder base rather than a drawn blueprint. Its first stage is the base; each later stage adds one section, and the build may end after any of them. Its blueprint shows how; `starter`, `minStages` and `adds` are described in [Blueprint Data](https://github.com/mess1re/axiomata/wiki/Blueprint-Data#ending-a-build-early).

A datapack can also add a blueprint of its own for a Siegeworks machine, such as a cheaper mantlet. Use the machine's `result` and section names from the table above. To appear at the drawing table, a new blueprint needs an outline; `"outline": "siegeworks:mantlet"` borrows the bundled drawing. Any item can be made the `starter` of such a blueprint instead, and then no drawing is needed.

Run `/reload` and check the server log. A broken file is reported with its pack and the field at fault, and the bundled blueprint is used instead. Files in the beta.6 format with lettered `key` ingredients still load.
