Siege engine projectiles use Axiomata's flight and impact calculations. Firing and recruit aiming use the same flight model. The default ammunition values are listed in [Ammunition Guide](Ammunition-Guide).

## Launch settings

Launch speed is set by the engine's `muzzleVelocity`, in m/s. Adjustable tension multiplies that speed. Projectile profiles set mass, diameter, drag and payload effects; see [Data Pack Reference](Data-Pack-Reference).

The shared flight, penetration, contact-impact and crack mechanics are described in [Axiomata Ballistics](https://github.com/mess1re/axiomata/wiki/Ballistics). Field definitions and units are in [Physics Profiles](https://github.com/mess1re/axiomata/wiki/Physics-Profiles).

## Terrain rules

Unbreakable blocks and blocks in the `siegeworks:projectile_proof` tag cannot be penetrated or fractured.

The server's [terrain rules](Server-Configuration#terrain-damage) control whether siege weapons may damage blocks and whether claim protection applies. `stoneFractureEnergy` changes the energy needed to fracture blocks, without changing flight or penetration resistance.

## Entity hits

Direct damage uses the engine's base damage, the projectile's entity multiplier and its current speed. Armour piercing reduces the armour mitigation applied to the hit. Siege engines use a separate structure-damage multiplier.

Bolts may continue through living targets if they retain enough speed. A bolt that stops attaches at its hit position and follows the target or the part of a siege engine it struck. Projectile hits also support multipart entities, including the Ender Dragon.

Some payloads apply area damage, an explosive charge or fire. Solid cannon balls and thrown stones have no explosive charge; their block destruction comes from impact energy. Jung-singijeons add an explosive charge, while incendiary pots spread fire when they break.

See [Data Pack Reference](Data-Pack-Reference) to change flight, impact effects or block materials.
