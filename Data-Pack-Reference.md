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
| `burnRate` | Share of the engine's health a fire takes each second, `0` to `1`. Default `0.015`; cannon carriages use `0.0075`. |
| `waxHoneycomb` | Honeycombs that wax the engine for good, so it never weathers. `0`, the default, means it cannot be waxed. |
| `bronzeCopper` | Copper ingots that give the engine a bronze barrel, for its looks only. `0`, the default, means it has none. |

An optional `damageConfig` determines what can damage the machine. Its `entityDamageSources`, `itemDamageSources` and `damageTypeSources` maps check an exact ID before `*`. `entityDamageMultipliers` scales damage from accepted entity types.

Movement and loading timings remain in [Server Configuration](Server-Configuration).

## Ram impact

Set `ramImpact` in `data/siegeworks/definitions/siege_engines/battering_ram.json`:

```json
"ramImpact": {
  "mass": 3500.0,
  "width": 0.625,
  "height": 0.625,
  "spread": 1.75
}
```

| Field | Meaning |
| --- | --- |
| `mass` | Log mass in kg; controls kinetic energy. Must be finite and non-negative. |
| `width`, `height` | Contact footprint in metres, from `0.0625` to `16`. |
| `spread` | Sideways reach beyond the footprint, in metres, from `0` to `4`. `0` restricts damage to direct contact. |

These are the defaults when fields are omitted. Strike speed comes from the swing animation, not `muzzleVelocity`. The impact uses [Axiomata contact damage](https://github.com/mess1re/axiomata/wiki/Ballistics#contact-impacts); spreading the strike wider shares the same energy between more blocks.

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

Field definitions, defaults and units are in [Axiomata Physics Profiles](https://github.com/mess1re/axiomata/wiki/Physics-Profiles#projectile-profiles).

Most profile IDs match projectile entity IDs. Alternate payloads share an entity type but use these separate profiles:

| Payload | Profile ID |
| --- | --- |
| Jung-singijeon | `siegeworks:explosive_singijeon` |
| Stone Grapeshot | `siegeworks:stone_scattershot` |
| Onager incendiary pot | `siegeworks:onager_fire_projectile` |
| Trebuchet incendiary pot | `siegeworks:trebuchet_fire_projectile` |

These are profile IDs, not inventory item IDs. So-singijeon items use `siegeworks:so_singijeon`; Jung-singijeon items use `siegeworks:jung_singijeon`.

The Tower Crossbow Bolt item is `siegeworks:tower_crossbow_bolt`; the Short Tower Crossbow Bolt item is `siegeworks:arcballista_bolt`.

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

Material fields, units and rule precedence are described in [Axiomata Physics Profiles](https://github.com/mess1re/axiomata/wiki/Physics-Profiles#block-materials). Siegeworks requires an explicit `priority` for tag rules. Unbreakable blocks and blocks in `siegeworks:projectile_proof` remain protected.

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
| `fireChance` | Probability of placing fire near the burst centre, 0 to 1; decreases towards the edge. The total is capped at 1. |
| `burnSeconds` | How long creatures caught by the burst burn. |
| `blastEnergy` | Explosive energy in joules, as in projectile `blast.energy`. |

Ingredient keys are item ids, or item tag ids with `#` in front, such as `"#minecraft:coals"`. An additive may add several values at once, for example `{ "fireRadius": 1.0, "blastEnergy": 5000 }`.

Pots remember the items put in them, not their effect, so a changed profile applies to pots already filled. When a pot is loaded, items the profile no longer accepts are removed from it. The fuse length is a server setting, `[rules.incendiary].fuseTicks`. The profile is sent to clients, so tooltips and pot messages follow it.

## Reloading

Run `/reload` after editing a datapack. Errors name the resource and source pack in the server log. If a catalog already has a working snapshot, an invalid reload keeps that snapshot. At world startup, a valid lower-priority profile can replace an invalid override; if no valid fallback exists, the world cannot start until the profile is fixed.

<a id="reloading-and-updating-from-beta5"></a>

## Older profile formats

Custom beta.5 profiles need conversion to format 2:

- Replace engine `projectileSpeed` with `muzzleVelocity`, choosing a launch speed in m/s.
- Replace projectile `drag` with `dragCoefficient` and `diameter`; the old fractional drag is not a drag coefficient.
- Move `armorPiercing` and `entityDamageMultiplier` to `entity.armorPiercing` and `entity.damage`.
- Move `shockRadius` and `shockDamageMultiplier` to `shock.radius` and `shock.damage`.
- Replace explosion-strength fields with `blast.energy` in joules.
- Remove `penetration`, `impactFuse`, `blockCostMultiplier`, `blockDamageMultiplier`, `energyLossMultiplier` and the old `shrapnel*` fields.

There is no one-to-one conversion for the former penetration, block-damage and explosion multipliers. Start from the current bundled profile and adjust its projectile and material values. Merely adding a new `formatVersion` does not convert old fields.

## Blueprints

Each machine is built from a blueprint at `data/siegeworks/blueprints/<machine>.json`. The format is described in [Axiomata's Blueprint Data](https://github.com/mess1re/axiomata/wiki/Blueprint-Data).

To change a machine's cost, put a file with the same path in a datapack. It replaces the bundled file completely, so copy the original from the mod jar and edit the copy. For example, a mantlet whose frame takes oak logs only:

```json
{
  "formatVersion": 3,
  "result": { "item": "siegeworks:mantlet_spawner", "entity": "siegeworks:mantlet" },
  "returns": { "#minecraft:logs": "minecraft:oak_log", "#minecraft:planks": "minecraft:oak_planks", "#c:ropes": "axiomata:rope" },
  "stages": [
    { "section": "wheels", "hits": 8,
      "materials": { "siegeworks:wheel": 2, "minecraft:iron_ingot": 2, "#minecraft:logs": 1 } },
    { "section": "posts", "hits": 20,
      "materials": { "minecraft:oak_log": 12, "#minecraft:planks": 16, "minecraft:iron_nugget": 27 } },
    { "section": "drawbar", "hits": 12,
      "materials": { "#minecraft:logs": 4, "#c:ropes": 4 } },
    { "section": "shield", "hits": 20,
      "materials": { "#minecraft:logs": 8, "#minecraft:planks": 12, "minecraft:iron_nugget": 18, "#c:ropes": 8 } }
  ]
}
```

Keep every stage and its `section` name. Sections are parts of the machine's model, in this order:

| Blueprint | Sections |
| --- | --- |
| `siegeworks:arcballista` | `wheels`, `carriage`, `bow` |
| `siegeworks:tower_crossbow` | `pedestal`, `stock`, `bow` |
| `siegeworks:battering_ram` | `wheel_right`, `wheel_left`, `bed`, `frame`, `braces`, `ram` |
| `siegeworks:serpentine` | `wheels`, `trail`, `cradle`, `barrel` |
| `siegeworks:culverin` | `wheels`, `trail`, `cradle`, `barrel` |
| `siegeworks:hwacha` | `wheels`, `cart`, `launcher` |
| `siegeworks:onager` | `wheel_right`, `wheel_left`, `bed`, `uprights`, `arm` |
| `siegeworks:mantlet` | `wheels`, `posts`, `drawbar`, `shield` |
| `siegeworks:mons_meg` | `axle_front`, `axle_rear`, `carriage`, `barrel` |
| `siegeworks:siege_tower` | `axle_front`, `axle_middle`, `axle_rear`, `lower_front`, `lower_sides`, `lower_floor`, `upper_front`, `upper_sides`, `upper_floor`, `battlements`, `winch`, `drawbridge` |
| `siegeworks:trebuchet` | `base`, `towers`, `trough`, `arm`, `sling` |

Siegeworks adds wheels and gun barrels to `axiomata:quality_cost_exempt`, so drawing quality does not increase their counts. To exempt other components, extend the [Axiomata item tag](https://github.com/mess1re/axiomata/wiki/Blueprint-Data#quality-cost-exemptions).

Materials and `hits` may change freely. Repair and dismantling costs follow the blueprint, so they change with it. Repair accepts any matching item for a tag. The blueprint's `returns` map selects the concrete item returned for a material tag, such as `"#minecraft:logs": "minecraft:oak_log"`; without a selected return, the first matching item is used.

The onager's blueprint was `siegeworks:catapult` before beta.10. The bundled `onager.json` lists that id in `aliases`, so blueprints drawn and sites started before the rename still work. A datapack that overrode `catapult.json` must move to `onager.json`.

A datapack can also add a blueprint of its own for a Siegeworks machine, such as a cheaper mantlet. Use the machine's `result` and section names from the table above. To appear at the drawing table, a new blueprint needs an outline; `"outline": "siegeworks:mantlet"` borrows the bundled drawing.

Run `/reload` and check the server log. A broken file is reported with its pack and the field at fault, and the bundled blueprint is used instead. Files in the older format with lettered `key` ingredients still load.

## Tool tags

To extend `#siegeworks:ladder_pushers`, use `data/siegeworks/tags/items/ladder_pushers.json` on Forge 1.20.1, or `data/siegeworks/tags/item/ladder_pushers.json` on NeoForge 1.21.1:

```json
{
  "replace": false,
  "values": ["othermod:polearm"]
}
```

Tagged tools do not need an entity-reach bonus. Untagged weapons use the threshold in [Ladder pushing settings](Server-Configuration#ladder-pushing). See [Forked Pole](Forked-Pole) for the interaction.

## Variable-length ladders

The siege ladder has no blueprint: it is crafted to length; see [Siege Ladder](Siege-Ladder).

## Vanilla datapack paths

Siegeworks' profile and blueprint directories above are the same on both versions. Minecraft's own recipe, tag and loot directories differ:

| Data | Forge 1.20.1 | NeoForge 1.21.1 |
| --- | --- | --- |
| Recipes | `data/<namespace>/recipes/` | `data/<namespace>/recipe/` |
| Item tags | `data/<namespace>/tags/items/` | `data/<namespace>/tags/item/` |
| Block tags | `data/<namespace>/tags/blocks/` | `data/<namespace>/tags/block/` |
| Entity-type tags | `data/<namespace>/tags/entity_types/` | `data/<namespace>/tags/entity_type/` |
| Loot tables | `data/<namespace>/loot_tables/` | `data/<namespace>/loot_table/` |

A shaped crafting recipe's result uses `"item"` in 1.20.1 and `"id"` in 1.21.1. Copy a recipe from the matching loader's released jar when writing a datapack.
