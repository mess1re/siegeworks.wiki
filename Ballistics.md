Siege engine projectiles use Axiomata's flight and impact calculations. Firing and recruit aiming use the same flight model. The default ammunition values are listed in [Ammunition Guide](Ammunition-Guide).

## Launch settings

Launch speed is set by the engine's `muzzleVelocity`, in m/s. Adjustable tension multiplies that speed. Projectile profiles set mass, diameter, drag and payload effects; see [Data Pack Reference](Data-Pack-Reference).

The shared flight, penetration, contact-impact and crack mechanics are described in [Axiomata Ballistics](https://github.com/mess1re/axiomata/wiki/Ballistics). Field definitions and units are in [Physics Profiles](https://github.com/mess1re/axiomata/wiki/Physics-Profiles).

## Terrain rules

Unbreakable blocks and blocks in the `siegeworks:projectile_proof` tag cannot be penetrated or fractured.

The server's [terrain rules](Server-Configuration#terrain-damage) control whether siege weapons may damage blocks and whether claim protection applies. `stoneFractureEnergy` changes the energy needed to fracture blocks, without changing flight or penetration resistance.

## Entity hits

Direct-hit damage is specified in HP at a reference speed. It scales with the square of the impact-to-reference speed ratio: `damage × (impact speed / reference speed)²`. The weapon normally supplies the base damage and launch reference speed; a projectile profile can override them with `directHit.damage` and `directHit.referenceSpeed`. Armour piercing reduces armour mitigation.

Siege engines receive damage according to their own target profile. Bolts, solid shot, small projectiles, fragments, explosions, melee attacks, impacts and fire can have different coefficients. Only one damage category applies to a hit; the coefficients are not multiplied together.

Bolts may continue through living targets if they retain enough speed. A bolt that stops attaches at its hit position and follows the target or the part of a siege engine it struck. Projectile hits also support multipart entities, including the Ender Dragon.

Block penetration and destruction use the projectile's physical properties, impact speed and the struck material. These calculations are separate from its direct HP damage. Hits can produce fragments from the projectile and the struck material; their available mass and energy limit the secondary damage.

Solid cannon balls and thrown stones have no explosive charge. A damaging cloud of secondary fragments is not a spherical explosion. Jung-singijeons carry an explosive charge, while incendiary pots spread fire when they break; their filling can add explosive energy.

See [Data Pack Reference](Data-Pack-Reference) to change flight, impact effects or block materials.
