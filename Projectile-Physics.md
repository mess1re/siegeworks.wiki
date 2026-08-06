# Projectile Physics

This page describes the implementation used by Siegeworks projectiles. Profiles are data-driven; see [Data Pack Reference](Data-Pack-Reference#projectile-physics-profiles) for the JSON format.

## Motion

Engine `projectileSpeed` is specified in blocks per second. Launch code converts it to blocks per tick and applies shot power where supported:

```text
initial speed = projectileSpeed / 20 * shotPower
```

After the normal projectile update, profile drag is applied every tick:

```text
velocity = velocity * max(0, 1 - drag)
```

The default siege-projectile gravity is `0.05` blocks/tick squared. Ballista bolts use `0.032`; short arcballista bolts use `0.026`.

## Kinetic energy and penetration

For current speed `v` and profile mass `m`:

```text
kineticEnergy    = 0.5 * max(0.01, m) * v^2
penetrationPower = kineticEnergy * max(0, penetration)
```

A block can be penetrated only when penetration power covers its cost. Unbreakable blocks have infinite cost.

```text
rawCost = max(0.05, hardness) * 560 + clampedBlastResistance * 115
blockCost = rawCost * density * softMaterialFactor * blockCostMultiplier
```

`density` combines square-root-scaled hardness and explosion resistance and is clamped to `0.05..3.0`. Very soft blocks use a `0.18` material factor; other soft blocks use `0.42`; dense materials use `1.0`.

Remaining speed is derived from remaining energy:

```text
remainingEnergy = kineticEnergy - blockCost * energyLossMultiplier
nextSpeed = sqrt(2 * remainingEnergy / max(0.01, mass))
```

The projectile stops if remaining energy is non-positive or its exit speed is below the material threshold. The normal continuation threshold is `1.2` blocks/tick, reduced to `0.18`, `0.35` or `0.75` for softer materials.

Living entities use a penetration cost based on body size, armor and armor toughness. Penetrated blocks consume energy according to the actual distance travelled through that block. A projectile that exits an entity or block keeps the reduced speed and scales its stored base damage by the same speed ratio.

## Entity damage

```text
speedMultiplier = clamp(0.78 + log1p(speed) * 0.24, 0.65, 1.75)
rawDamage = baseDamage * entityDamageMultiplier * speedMultiplier
finalTargetDamage = lerp(armorPiercing, damageAfterArmor(rawDamage), rawDamage)
```

`armorPiercing` interpolates between normal post-armor damage and the unarmored result. Siege engines receive structural impact damage derived from projectile energy, mass and material coupling instead of living-entity armor handling.

When a team has friendly fire disabled, siege projectiles ignore entities allied to the responsible operator and siege engines deployed by that team. Ballista bolts can damage enemy siege engines; their default direct-damage multiplier against siege engines is `0.45`.

## Shock and explosions

Shock radius and damage scale logarithmically with speed and are clamped. Explosive profiles use:

```text
speedFactor = 0.7 + log1p(speed) * speedExplosionScale
explosionPower = baseExplosionPower * clamp(speedFactor, 0.65, 1.75)
```

`impactFuse=true` detonates the projectile on impact instead of attempting normal kinetic continuation. Radial damage falls with distance and line-of-sight exposure. `shrapnelFragments`, `shrapnelRadius` and `shrapnelDamage` define the secondary fragment burst.

Destroyed blocks may become short-lived physical debris. Creation is limited by one shared per-world, per-tick budget so several simultaneous impacts cannot create an unbounded number of falling block entities. Physical debris can be limited or disabled without changing the underlying explosion or penetration result; see [Server Configuration](Server-Configuration#physical-block-debris).

## Cumulative block damage

Impact shock and the battering ram can damage blocks without destroying them immediately. Damage is accumulated by block position:

```text
progress += damageFactor / blockHardness
```

Minecraft break stages are shown from 0 through 9. The block breaks when progress reaches `1.0`. Damage records are cleaned over time and are cleared if the block state changes.

## Built-in profile summary

| Projectile | Mass | Penetration | Drag | Block damage | Entity damage | Explosion | Shrapnel |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Short ballista bolt | 16 | 0.85 | 0.0007 | 0.25 | 1.10 | 0 | 0 |
| Ballista bolt | 28 | 1.25 | 0.0009 | 0.45 | 1.35 | 0 | 0 |
| Ribauldequin ball | 18 | 0.65 | 0.0015 | 0.70 | 1.30 | 0 | 0 |
| Cannon ball | 52 | 0.95 | 0.0015 | 1.10 | 1.30 | 0 | 0 |
| Giant cannon ball | 220 | 1.55 | 0.0020 | 1.60 | 1.43 | 3.8 | 0 |
| Keg of gunpowder | 20 | 0.12 | 0.0030 | 0.22 | 0.75 | 0.55 | 56 |
| Barrel of gunpowder | 55 | 0.18 | 0.0035 | 0.28 | 0.90 | 1.15 | 112 |
| Mangonel projectile | 60 | 0.35 | 0.0030 | 0.80 | 1.55 | 1.0 | 0 |
| Trebuchet projectile | 90 | 0.55 | 0.0025 | 1.90 | 1.50 | 2.6 | 0 |
| Singijeon | 1.2 | 0.08 | 0.0015 | 0 | 1.10 | 0 | 0 |
