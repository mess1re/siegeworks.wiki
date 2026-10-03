Siegeworks loads engine, projectile and block-material profiles from server datapacks. A higher-priority file with the same namespace and path replaces the built-in file; fields are not merged.

Profiles use format 2. Set `"formatVersion": 2` in new files. If the field is present, it must be 2. Old fields and unknown fields are rejected rather than silently ignored.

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

Exact block rules take precedence over tag rules. Within each group, higher priority wins; equal priorities are ordered by rule ID. Only the first matching rule is used. Omitted material fields use the built-in calculation, not another rule's values.

`strength`, `drag` and `fractureEnergy` must be finite and greater than zero. `projectileResistance` may be zero. Collision volume and porosity still scale the material values. Unbreakable and `siegeworks:projectile_proof` blocks remain protected.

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

Siegeworks blueprints are stored under:

```text
data/<namespace>/blueprints/*.json
```

They use [Axiomata's blueprint and staged-construction format](https://github.com/mess1re/axiomata/wiki/Blueprint-Data).
