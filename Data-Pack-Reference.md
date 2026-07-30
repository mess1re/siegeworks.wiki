# Data Pack Reference

Siegeworks loads engine and projectile definitions from server data packs. Files with the same namespace and path override lower-priority resources after `/reload`.

## Engine definitions

Path:

```text
data/<namespace>/definitions/siege_engines/<engine_id>.json
```

Example:

```json
{
  "baseDamage": 44.0,
  "baseReload": 120,
  "projectileSpeed": 150.0,
  "accuracyMultiplier": 1.2,
  "knockback": 265.0,
  "damageConfig": {
    "entityDamageSources": {
      "minecraft:vindicator": true,
      "*": false
    },
    "itemDamageSources": {
      "minecraft:iron_axe": true,
      "*": false
    },
    "damageTypeSources": {
      "projectile": false,
      "explosion": true,
      "*": false
    },
    "entityDamageMultipliers": {
      "siegeworks:ballista_bolt_projectile": 0.45,
      "siegeworks:arcballista_bolt_projectile": 0.45,
      "*": 1.0
    }
  }
}
```

| Field | Default | Meaning |
| --- | ---: | --- |
| `playerSpeed` | 0.05 | Fallback player movement speed; built-in engines use the server TOML value |
| `horseSpeed` | 0.1 | Fallback horse movement speed; built-in engines use the server TOML value |
| `knockback` | 0 | Engine knockback resistance data |
| `baseDamage` | 25 | Base projectile or melee damage |
| `baseReload` | 90 | Winding/reload duration used by the engine implementation |
| `projectileSpeed` | 140 | Launch speed in blocks per second |
| `accuracyMultiplier` | 1.2 | Random spread scale; lower values are more accurate |
| `damageConfig` | built-in defaults | Sources allowed to damage the engine |

Damage maps first check an exact ID, then `*`. Supported damage-type keys are `projectile` and `explosion`. `entityDamageMultipliers` scales accepted direct damage by the direct entity type; it does not make a denied source valid by itself.

## Projectile physics profiles

Path:

```text
data/<namespace>/definitions/projectile_physics/<projectile_entity_id>.json
```

Example:

```json
{
  "mass": 52.0,
  "penetration": 1.08,
  "drag": 0.0015,
  "impactFuse": false,
  "blockCostMultiplier": 0.76,
  "blockDamageMultiplier": 1.15,
  "energyLossMultiplier": 0.56,
  "armorPiercing": 0.32,
  "entityDamageMultiplier": 1.08,
  "shockRadius": 4.3,
  "shockDamageMultiplier": 1.0,
  "baseExplosionPower": 0.0,
  "speedExplosionScale": 0.15,
  "shrapnelFragments": 0,
  "shrapnelRadius": 0.0,
  "shrapnelDamage": 0.0
}
```

| Field | Default | Meaning |
| --- | ---: | --- |
| `mass` | 40 | Kinetic-energy mass term |
| `penetration` | 0.65 | Multiplier converting energy to penetration budget |
| `drag` | 0.0015 | Fraction of velocity removed each tick |
| `impactFuse` | false | Detonate on impact instead of kinetic continuation |
| `blockCostMultiplier` | 1 | Multiplier on block/entity penetration cost |
| `blockDamageMultiplier` | 1 | Multiplier on impact block damage |
| `energyLossMultiplier` | 2 | Energy removed by penetration cost |
| `armorPiercing` | 0 | Armor-compensation scale in entity damage |
| `entityDamageMultiplier` | 1 | Base entity-damage multiplier |
| `shockRadius` | 3 | Base radius of impact shock |
| `shockDamageMultiplier` | 0.75 | Shock damage scale |
| `baseExplosionPower` | 0 | Base impact explosion power |
| `speedExplosionScale` | 0.15 | Speed contribution to explosion power |
| `shrapnelFragments` | 0 | Number of fragment traces |
| `shrapnelRadius` | 0 | Fragment reach |
| `shrapnelDamage` | 0 | Maximum fragment damage |

The filename must match the projectile entity path. For example, `data/siegeworks/definitions/projectile_physics/cannon_ball.json` configures `siegeworks:cannon_ball`.

See [Projectile Physics](Projectile-Physics) for formulas and interaction between fields.

## Blueprints

Siegeworks construction recipes are ScrollWright blueprints under:

```text
data/siegeworks/blueprints/*.json
```

The full format is documented in the [ScrollWright Blueprint JSON reference](https://github.com/mess1re/scrollwright/wiki/Blueprint-JSON).
