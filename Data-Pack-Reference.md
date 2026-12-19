Siegeworks reads these files from server datapacks:

| Data | Path | `formatVersion` |
| --- | --- | --- |
| [Engine profiles](#engine-profiles) | `data/<namespace>/definitions/siege_engines/` | 3 |
| [Projectile profiles](#projectile-profiles) | `data/<namespace>/definitions/projectile_physics/` | 3 |
| [Entity materials](#entity-materials) | `data/<namespace>/definitions/entity_materials/` | not used |
| [Entity mass](#engine-profiles) | `data/<namespace>/definitions/entity_masses/` | not used |
| [Block materials](#block-materials) | `data/<namespace>/definitions/block_materials/` | 3 |
| [Incendiary pots](#incendiary-pots) | `data/siegeworks/definitions/pot_fillings/incendiary.json` | 3 |
| [Structure damage](#structure-damage) | `data/<namespace>/definitions/structure_damage/` | not used |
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
  "formatVersion": 3,
  "max_supported_mass_kg": 250,
  "maxHealth": 70.0,
  "baseDamage": 220.0,
  "muzzleVelocity": 300.0,
  "accuracyMultiplier": 0.07,
  "scattershot": {
    "capacity": 12,
    "minPellets": 1,
    "maxPellets": 12,
    "pelletsPerLoadedItemMin": 2,
    "pelletsPerLoadedItemMax": 3,
    "spreadDegrees": 5.5,
    "baseDamagePerPellet": 20.0
  }
}
```

| Field | Meaning |
| --- | --- |
| `max_supported_mass_kg` | Maximum load in kilograms (positive) before the machine takes [overload damage](Operating-Siege-Engines#load-limits). Omit for effectively unlimited capacity. |
| `maxHealth` | Engine durability. If omitted, the entity type's registered value is used. |
| `baseDamage` | Direct-hit HP at the launch reference speed, unless overridden by the projectile's `directHit.damage`. It does not set wall-breaking energy. |
| `muzzleVelocity` | Launch speed in m/s. Adjustable tension multiplies it. |
| `accuracyMultiplier` | Launch inaccuracy. |
| `scattershot` | Capacity, pellet count, spread and base damage for supported grapeshot loads. |
| `burnRate` | Share of the engine's health a fire takes each second, `0` to `1`. Default `0.015`; cannon carriages use `0.0075`. |
| `waxHoneycomb` | Honeycombs that wax the engine for good, so it never weathers. `0`, the default, means it cannot be waxed. |
| `bronzeCopper` | Copper ingots that give the engine a bronze barrel, for its looks only. `0`, the default, means it has none. |

An optional `damageConfig` determines what can damage the machine. Its `entityDamageSources`, `itemDamageSources` and `damageTypeSources` maps check an exact ID before `*`. Receiving-side damage coefficients belong in [Structure damage](#structure-damage).

A machine's own mass matters when it rides on another structure. For example, `data/siegeworks/definitions/entity_masses/culverin.json` sets the culverin's mass to 790 kg. Its engine profile lets it **carry** 250 kg. See [Axiomata's load calculation](https://github.com/mess1re/axiomata/wiki/Collision-API#supported-load).

Movement and loading timings remain in [Server Configuration](Server-Configuration).

Use `impactMaterial` for a single material such as `"axiomata:wood"` or an inline material object. To give individual parts different materials, use [entity materials](#entity-materials). Target HP damage coefficients are configured separately in [Structure damage](#structure-damage).

## Ram impact

The `ramImpact` field in `data/siegeworks/definitions/siege_engines/battering_ram.json` sets the contact area and spread. These are the bundled values.

```json
{
  "ramImpact": {
    "mass": 3500.0,
    "width": 0.5,
    "height": 0.5,
    "spread": 1.75
  }
}
```

| Field | Meaning |
| --- | --- |
| `mass` | Log mass in kg; controls kinetic energy. Must be finite and non-negative. |
| `width`, `height` | Contact footprint in metres, from `0.0625` to `16`. |
| `spread` | Sideways reach beyond the footprint, in metres, from `0` to `4`. `0` restricts damage to direct contact. |

The bundled ram uses 0.5 m for both dimensions. If your pack omits `width` or `height`, the missing dimension falls back to 0.625 m. Strike speed comes from the swing animation, not `muzzleVelocity`. The impact uses [Axiomata contact damage](https://github.com/mess1re/axiomata/wiki/Ballistics#contact-impacts); spreading the strike wider shares the same energy between more blocks.

## Projectile profiles

Path:

```text
data/<namespace>/definitions/projectile_physics/<profile_id>.json
```

Example: `data/siegeworks/definitions/projectile_physics/tower_crossbow_bolt_projectile.json`:

```json
{
  "formatVersion": 3,
  "mass": 0.5,
  "dragCoefficient": 1.5,
  "diameter": 0.03,
  "hardness": 3,
  "material": "axiomata:iron",
  "fragmentBlock": "minecraft:iron_block",
  "directHit": {
    "disablesShield": true,
    "armorPiercing": 0.75,
    "damageType": "axiomata:bolt"
  }
}
```

`mass` is in kilograms and `diameter` in metres. `dragCoefficient` controls aerodynamic drag. `hardness` limits the block resistance a projectile can penetrate. `material` describes its physical behaviour on impact; `fragmentBlock` selects the block material used to depict its fragments.

| Material field | Meaning |
| --- | --- |
| `density` | Density, kg/m³. |
| `strength` | Penetration resistance, Pa. |
| `drag` | Inertial resistance coefficient for penetration. |
| `fractureEnergy` | Energy density required to fracture the material, J/m³. |
| `surfaceEnergy` | Surface energy used in fragmentation, J/m². |
| `fragmentSize` | Representative fragment size, metres. |
| `ejectionFraction` | Fraction of available energy used to eject fragments, 0–1. |

`directHit.damage` optionally overrides the launcher's direct HP damage, and `directHit.referenceSpeed` sets its reference speed in m/s. Damage scales with the squared speed ratio. `directHit.armorPiercing` is between 0 and 1, and `directHit.damageType` is a registered damage type. Do not use the former `entity` or `shock` objects.

Set `directHit.disablesShield` to `true` to put a blocking shield on cooldown. This does not guarantee penetration. See [Ricochets and shields](Ballistics#ricochets-and-shields).

Optional `motor` sets `thrust` in newtons and `burnTime` in seconds. `blast.energy` is explosive energy in joules; `blast.radius` and `blast.damage` must be supplied together to add area HP damage. `casingMass`, in kilograms, is the portion of total mass available as an explosive casing. `fire` uses `radius`, `chance` and `burnSeconds`.

Most profile IDs match projectile entity IDs. Alternate payloads share an entity type but use these separate profiles:

| Payload | Profile ID |
| --- | --- |
| Jung-singijeon | `siegeworks:explosive_singijeon` |
| Stone Grapeshot | `siegeworks:stone_scattershot` |
| Onager incendiary pot | `siegeworks:onager_fire_projectile` |
| Trebuchet incendiary pot | `siegeworks:trebuchet_fire_projectile` |
| Stone Cannonball | `siegeworks:stone_cannon_ball` |
| Hand Cannon ball | `siegeworks:hand_cannon` |
| Arquebus ball | `siegeworks:arquebus` |

These are profile IDs, not inventory item IDs. So-singijeon items use `siegeworks:so_singijeon`; Jung-singijeon items use `siegeworks:jung_singijeon`.

The Long Tower Crossbow Bolt item is `siegeworks:tower_crossbow_bolt`; the Short Arcballista Bolt item is `siegeworks:arcballista_bolt`.

Projectile profiles are sent to clients when they join and after a successful reload. Clients do not need a separate copy of the server's datapack to use its flight profiles.

## Ricochets

The entity type tag `siegeworks:ricocheting` includes iron, stone and giant cannonballs and both heavy crossbow bolts. To remove an entry, override the tag with `"replace": true` and list the types you want to keep. Use `tags/entity_types/` on 1.20.1 or `tags/entity_type/` on 1.21.1.

For blocks, Siegeworks checks these rules in order.

1. Blocks in `siegeworks:no_ricochet` and blocks containing fluid cannot deflect shots.
2. Block tags `siegeworks:ricochet/stone`, `siegeworks:ricochet/wood`, `siegeworks:ricochet/metal` and `siegeworks:ricochet/soft` override the material.
3. An explicit `ricochetSurface` on the block's `impactMaterial` selects a surface. Use `none` to prevent a bounce or `auto` to let Siegeworks infer it from the block.

## Entity materials

The culverin has a wooden carriage and an iron gun. Its file is `data/siegeworks/definitions/entity_materials/culverin.json`.

```json
{
  "entity": "siegeworks:culverin",
  "material": "axiomata:wood",
  "groups": {
    "cannon": "axiomata:iron"
  }
}
```

`groups` takes collision group names. For the culverin, `cannon` is the collision group and `barrel` is a construction stage. The battering ram uses `fittings` for its iron parts.

An exact entity ID takes precedence over a tag rule. To define a material for another mod's machine, see [Axiomata's entity materials](https://github.com/mess1re/axiomata/wiki/Physics-Profiles#entity-materials). Reusable materials live in `data/<namespace>/definitions/materials/`. Existing inline materials still work.

## Block materials

Path:

```text
data/<namespace>/definitions/block_materials/<rule_id>.json
```

The file name identifies a rule, not a block. Each rule selects either one `block` or one `tag`, never both, and supplies at least one material value.

```json
{
  "formatVersion": 3,
  "block": "minecraft:stone_bricks",
  "strength": 16700000.0,
  "drag": 625.0,
  "fractureEnergy": 80000.0,
  "projectileResistance": 6.0
}
```

Material fields, units and rule precedence are described in [Axiomata Physics Profiles](https://github.com/mess1re/axiomata/wiki/Physics-Profiles#block-materials). Siegeworks requires an explicit `priority` for tag rules. Unbreakable blocks and blocks in `siegeworks:projectile_proof` remain protected.

An optional `impactMaterial` object supplies physical material coefficients for secondary fragments. Its fields match the projectile `material` object above.

## Structure damage

Set receiving-side HP multipliers in `data/<namespace>/definitions/structure_damage/<entity_id>.json`. For example, `data/siegeworks/definitions/structure_damage/culverin.json`:

```json
{
  "multipliers": {
    "bolt": 0.3,
    "solid_projectile": 0.5,
    "light_projectile": 0.1,
    "fragment": 0.03
  }
}
```

Accepted categories are `bolt`, `solid_projectile`, `light_projectile`, `fragment`, `explosion`, `melee`, `impact`, `fire` and `other`. Omitted categories use `1`; values must be finite and non-negative. Only the most specific category applies, once per hit. These files do not take `formatVersion`. They affect the target's HP loss rather than projectile penetration or terrain damage.

## Incendiary pots

What goes into an incendiary pot and what each ingredient does is set by `data/siegeworks/definitions/pot_fillings/incendiary.json`. A datapack file at the same path replaces it whole. The bundled file:

```json
{
  "formatVersion": 3,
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

Custom profiles from earlier releases need conversion to format 3. Start with the current bundled profile and copy your intended adjustments into it:

- Replace engine `projectileSpeed` with `muzzleVelocity`, choosing a launch speed in m/s.
- Replace projectile `drag` with `dragCoefficient` and `diameter`; the old fractional drag is not a drag coefficient.
- Replace `entity` with `directHit`. `directHit.damage` is HP at a reference speed, not the former `entity.damage` multiplier.
- Move armour piercing to `directHit.armorPiercing` and choose an appropriate `directHit.damageType`.
- Remove projectile-side `entity.structure`; use a receiving-side `structure_damage` profile for each machine.
- Remove `shock`, `shockRadius` and `shockDamageMultiplier`. Solid impact uses physical damage and secondary fragments; do not convert these into an invented explosive charge.
- Replace explosion-strength fields with `blast.energy` in joules.
- Remove `penetration`, `impactFuse`, `blockCostMultiplier`, `blockDamageMultiplier`, `energyLossMultiplier` and the old `shrapnel*` fields.

There is no one-to-one conversion for the former penetration, block-damage and explosion multipliers. Start from the current bundled profile and adjust its projectile and material values. Merely adding a new `formatVersion` does not convert old fields.

## Blueprints

Each machine is built from a blueprint at `data/siegeworks/blueprints/<machine>.json`. The hand cannon and arquebus use item-result blueprints in the same directory: their `result` contains only `item`, without `entity`, and the assembly screen produces the item. The format is described in [Axiomata's Blueprint Data](https://github.com/mess1re/axiomata/wiki/Blueprint-Data).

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

To extend `#siegeworks:ladder_pushers`, use `data/siegeworks/tags/items/ladder_pushers.json` on Minecraft 1.20.1, or `data/siegeworks/tags/item/ladder_pushers.json` on Minecraft 1.21.1, on either supported loader:

```json
{
  "replace": false,
  "values": ["othermod:polearm"]
}
```

Tagged tools do not need an entity-reach bonus. Untagged weapons use the threshold in [Ladder pushing settings](Server-Configuration#ladder-pushing). See [Forked Pole](Forked-Pole) for the interaction.

## Variable-length ladders

The siege ladder has no blueprint: it is crafted to length; see [Siege Ladder](Siege-Ladder).

## Casting recipes

Override `data/siegeworks/recipes/iron_round_shot.json` on 1.20.1, or `data/siegeworks/recipe/iron_round_shot.json` on 1.21.1:

```json
{
  "type": "siegeworks:casting",
  "ingredient": { "tag": "siegeworks:iron_ingots" },
  "result": "siegeworks:cannon_ball",
  "reference_caliber": 120,
  "reference_cost": 1,
  "max_batch": 16
}
```

`reference_caliber` is a valid calibre in millimetres (5–490, in steps of 5). `reference_cost` is the ingredient count for one ball of that calibre. Cost scales with the cube of the selected-to-reference calibre ratio: large balls round the cost up; smaller balls use one ingredient and round the output count down, capped by `max_batch`. Both `reference_cost` and `max_batch` accept 1–64. The result must be a calibre-aware round-shot item.

## Vanilla datapack paths

Siegeworks' profile and blueprint directories above are the same on both versions. Minecraft's own recipe, tag and loot directories differ:

| Data | Minecraft 1.20.1 | Minecraft 1.21.1 |
| --- | --- | --- |
| Recipes | `data/<namespace>/recipes/` | `data/<namespace>/recipe/` |
| Item tags | `data/<namespace>/tags/items/` | `data/<namespace>/tags/item/` |
| Block tags | `data/<namespace>/tags/blocks/` | `data/<namespace>/tags/block/` |
| Entity-type tags | `data/<namespace>/tags/entity_types/` | `data/<namespace>/tags/entity_type/` |
| Loot tables | `data/<namespace>/loot_tables/` | `data/<namespace>/loot_table/` |

A shaped crafting recipe's result uses `"item"` in 1.20.1 and `"id"` in 1.21.1. Copy a recipe from the matching loader's released jar when writing a datapack.
