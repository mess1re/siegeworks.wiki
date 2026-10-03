Siege engine projectiles use the same flight model for firing and recruit aiming. The default ammunition values are listed in [Ammunition Guide](Ammunition-Guide).

## Flight

One block is treated as one metre. Launch speed is set by the engine's `muzzleVelocity`, in m/s. Adjustable tension multiplies that speed; Minecraft movement uses the result divided by 20.

Gravity is 9.81 m/s². Air resistance depends on mass, diameter and drag coefficient, and increases with speed. Hwacha rockets accelerate under motor thrust until their fuel runs out, then continue under drag and gravity.

## Block impacts

Penetration depends on projectile mass, diameter and impact speed, the material's strength and resistance, and the thickness of its collision shape. The projectile loses speed while passing through material. Its `hardness` also limits which blocks it can penetrate.

Blocks that stop a projectile can still take impact damage. Energy lost at the impact produces a crater and cracks around it. A hard projectile and a brittle stone payload do not leave the same crater, even at the same kinetic energy.

Unbreakable blocks and blocks in the `siegeworks:projectile_proof` tag cannot be penetrated or fractured.

## Cracks and debris

Cracks accumulate at each block position and use the vanilla break-stage overlay. They are saved with the world and do not heal over time. Removing the block or changing its state clears its damage.

Destroyed blocks may produce flying debris. The debris limit does not change block destruction or projectile damage.

The server's [terrain rules](Server-Configuration#terrain-damage) control whether siege weapons may damage blocks and whether claim protection applies. `stoneFractureEnergy` changes the energy needed to fracture blocks, without changing flight or penetration resistance.

## Entity hits

Direct damage uses the engine's base damage, the projectile's entity multiplier and its current speed. Armour piercing reduces the armour mitigation applied to the hit. Siege engines use a separate structure-damage multiplier.

Bolts may continue through living targets if they retain enough speed. A bolt that stops attaches at its hit position and follows the target or the part of a siege engine it struck. Projectile hits also support multipart entities, including the Ender Dragon.

Some payloads apply area damage, an explosive charge or fire. Solid cannon balls and thrown stones have no explosive charge; their block destruction comes from impact energy. Jung-singijeons add an explosive charge, while incendiary pots spread fire when they break.

See [Data Pack Reference](Data-Pack-Reference) to change flight, impact effects or block materials.
