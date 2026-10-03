Values below are the built-in defaults. Datapacks can replace them; see [Data Pack Reference](Data-Pack-Reference). Tension multiplies the listed bolt and stone-thrower launch speeds.

## Bolts

| | Tower Crossbow Bolt | Short Tower Crossbow Bolt |
| --- | --- | --- |
| Item | ![Tower Crossbow Bolt](images/items/tower-crossbow-bolt.png) | ![Short Tower Crossbow Bolt](images/items/arcballista-bolt.png) |
| Launcher | Tower Crossbow | Arcballista |
| Stack size | 16 | 16 |
| Launch speed at 100% tension | 120 m/s | 140 m/s |
| Mass | 0.5 kg | 0.2 kg |
| Diameter | 0.03 m | 0.02 m |
| Armour piercing | 0.75 | 0.55 |

The heavier Tower Crossbow Bolt has more impact energy and can penetrate tougher cover. The short bolt is faster but carries less mass. Whether either bolt passes through a block depends on the material, thickness and speed at impact.

Both can penetrate living targets. A bolt stopped by a surviving target stays attached at the point it hit; one that passes through continues flying.

## Gunpowder artillery

### Solid shot

| | Cannon Ball | Giant Cannon Ball |
| --- | --- | --- |
| Item | ![Cannon Ball](images/items/cannon-ball.png) | ![Giant Cannon Ball](images/items/giant-cannon-ball.png) |
| Launcher | Culverin, Serpentine | Mons Meg |
| Stack size | 8 | 2 |
| Launch speed | Culverin: 300 m/s; Serpentine: 330 m/s | 315 m/s |
| Mass | 8 kg | 150 kg |
| Diameter | 0.12 m | 0.49 m |

Both are solid shot, not explosive shells. They penetrate blocks, damage the surrounding material and apply area damage at impact. The larger ball makes a much wider breach; the smaller ball can bore a narrower channel through harder material.

### Iron-nugget grapeshot

![Iron Nugget](images/items/iron-nugget.png)

Field guns use **Iron Nuggets** as grapeshot. Each loaded nugget produces 2–3 pellets. Using the ramrod advances the loading sequence before full capacity is reached.

| Gun | Nugget capacity | Full-load pellet count | Spread |
| --- | ---: | ---: | ---: |
| Culverin | 12 | 24–36 | 5.5° |
| Serpentine | 16 | 32–48 | 5.5° |
| Mons Meg | 24 | 48–72 | 7.5° |

Each iron pellet has a mass of 0.2 kg and a diameter of 0.04 m. Pellets leave at the gun's launch speed, spread out and lose speed in flight.

## Stone-thrower payloads

### Stone

![Stone](images/items/stone.png)

The vanilla **Stone** item uses the payload profile of the machine that launches it.

| Launcher | Launch speed at 100% tension | Mass | Diameter |
| --- | ---: | ---: | ---: |
| Mangonel | 30 m/s | 26 kg | 0.27 m |
| Trebuchet | 43 m/s | 136 kg | 0.46 m |

Thrown stones damage blocks and nearby entities through impact, without an explosive charge. The trebuchet throws a much heavier stone.

### Stone Grapeshot

![Stone Grapeshot](images/items/grapeshot.png)

One Stone Grapeshot produces **48–64 stone pellets** at release. The mangonel uses a 10° spread and the trebuchet an 8° spread. Each pellet has a mass of 0.15 kg and a diameter of 0.05 m. Stone Grapeshot stacks to 2.

### Incendiary Projectile

![Incendiary Projectile](images/items/fire-projectile.png)

An incendiary pot breaks on impact, damages nearby targets and attempts to place fire within 8 blocks. Targets caught by its splash burn for 12 seconds. Its area-damage radius varies with impact speed.

The mangonel's pot has a mass of 10 kg; the trebuchet's has a mass of 30 kg. Neither uses the stone payload's kinetic block-fracturing impact. Incendiary Projectiles do not stack.

## Hwacha rockets

| | So-singijeon | Jung-singijeon |
| --- | --- | --- |
| Item | ![So-singijeon](images/items/singijeon.png) | ![Jung-singijeon](images/items/explosive-singijeon.png) |
| Stack size | 64 | 64 |
| Mass | 0.10 kg | 0.12 kg |
| Diameter | 0.02 m | 0.03 m |
| Motor thrust | 4 N | 5.6 N |
| Burn time | 1 s | 1.35 s |
| Impact | Direct damage; embeds when stopped by a block | Direct damage, explosion, area damage, fire and knockback |

The rockets have different flight profiles: the Jung-singijeon is heavier and wider, with a stronger, longer-burning motor. Its explosive charge adds 30,000 J at impact, ignites affected targets for 5 seconds and may place fire nearby.

A Hwacha holds up to 70 rockets in any mixture and fires them in loaded order.

## Fire Arrow

![Fire Arrow](images/items/fire-arrow.png)

Fire Arrows are bow ammunition with a velocity multiplier of **0.7**. The arrow is ignited when the shooter carries Flint and Steel. Fire Arrows stack to 64.
