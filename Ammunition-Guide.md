Values below are the built-in defaults. Datapacks can replace them; see [Data Pack Reference](Data-Pack-Reference). Tension multiplies the listed bolt and stone-thrower launch speeds.

## Ground stacks

Right-click a placed ammunition stack with an empty hand to take one projectile. Your inventory needs room for it. Using the matching ammunition item adds to the stack instead.

## Bolts

| | Long Tower Crossbow Bolt | Short Arcballista Bolt |
| --- | --- | --- |
| Item | ![Long Tower Crossbow Bolt](images/items/tower-crossbow-bolt.png) | ![Short Arcballista Bolt](images/items/arcballista-bolt.png) |
| Launcher | Tower Crossbow | Arcballista |
| Stack size | 16 | 16 |
| Launch speed at 100% tension | 120 m/s | 140 m/s |
| Mass | 0.5 kg | 0.2 kg |
| Diameter | 0.03 m | 0.02 m |
| Armour piercing | 0.75 | 0.55 |

The heavier Long Tower Crossbow Bolt has more impact energy and can penetrate tougher cover. The short bolt is faster but carries less mass. Whether either bolt passes through a block depends on the material, thickness and speed at impact.

Both can penetrate living targets. A bolt stopped by a surviving target stays attached at the point it hit; one that passes through continues flying.

## Gunpowder artillery

### Solid shot

| | Iron Cannonball | Stone Cannonball | Giant Stone Cannonball |
| --- | --- | --- | --- |
| Item | ![Iron Cannonball](images/items/cannon-ball.png?v=baeff495138e) | ![Stone Cannonball](images/items/stone-cannon-ball.png?v=9af2d6d68f28) | ![Giant Stone Cannonball](images/items/giant-cannon-ball.png?v=9af2d6d68f28) |
| Launcher | Culverin, Serpentine | Culverin, Serpentine | Mons Meg |
| Calibre | 120 mm for field guns | 120 mm | 490 mm |
| Stack size | 8 at 120 mm | 8 | 2 |
| Launch speed | Culverin: 300 m/s; Serpentine: 330 m/s | Culverin: 300 m/s; Serpentine: 330 m/s | 315 m/s |
| Mass | 8 kg at 120 mm | about 2.35 kg | 150 kg |
| Obtaining | [Casting Table](Casting-Table) | 1 Stone → 4 in a stonecutter | 1 Stone → 1 in a stonecutter |

These are solid projectiles. Penetration, broken blocks and secondary fragments come from impact and the materials involved, without an explosive charge. Iron and stone shot have different mass and material properties. Mons Meg accepts its giant stone ball; a cast 490 mm iron ball is not a substitute.

### Small calibres

The [Hand Cannon](Handheld-Firearms) uses **20 mm** iron balls and the **Arquebus** uses **15 mm** iron balls. Both are made at the Casting Table. The table also offers other calibres from 5 to 490 mm; a weapon accepts only its required calibre.

Iron balls stack by calibre: **16** at 5–100 mm, **8** at 105–160 mm, **4** at 165–300 mm and **2** at 305–490 mm. Their placed models also scale with calibre.

### Iron-nugget grapeshot

![Iron Nugget](images/items/iron-nugget.png)

Field guns use **Iron Nuggets** as grapeshot. Each loaded nugget produces 2–3 pellets. Using the rammer advances the loading sequence before full capacity is reached.

| Gun | Nugget capacity | Full-load pellet count | Spread |
| --- | ---: | ---: | ---: |
| Culverin | 12 | 24–36 | 5.5° |
| Serpentine | 16 | 32–48 | 5.5° |
| Mons Meg | 24 | 48–72 | 7.5° |

Each iron pellet has a mass of 0.2 kg and a diameter of 0.04 m. Pellets leave at the gun's launch speed, spread out and lose speed in flight.

## Stone-thrower payloads

### Stone

![Stone](images/items/stone.png)

Onagers and trebuchets accept **Stone, Cobblestone, Mossy Cobblestone, Deepslate, Cobbled Deepslate, Blackstone, Andesite, Diorite, Granite, Tuff, Calcite and Dripstone Block**. The loaded and flying projectile keeps the appearance of the selected block. These blocks use the stone payload profile of the machine that launches them.

| Launcher | Launch speed at 100% tension | Mass | Diameter |
| --- | ---: | ---: | ---: |
| Onager | 30 m/s | 26 kg | 0.27 m |
| Trebuchet | 43 m/s | 136 kg | 0.46 m |

Thrown stones damage blocks and nearby entities through impact, without an explosive charge. The trebuchet throws a much heavier stone.

### Stone Grapeshot

![Stone Grapeshot](images/items/grapeshot.png)

One Stone Grapeshot produces **48–64 stone pellets** at release. The onager uses a 10° spread and the trebuchet an 8° spread. Each pellet has a mass of 0.15 kg and a diameter of 0.05 m. Stone Grapeshot stacks to 2.

### Incendiary Pot

![Incendiary Pot](images/items/fire-projectile.png)

An incendiary pot starts as a **Clay Pot**, crafted from five bricks; see [Items and Recipes](Items-and-Recipes#recipes). Place it and fill it by right-clicking it with ingredients:

1. **Base:** one charcoal and one honeycomb, in either order. Without its base a pot does not burn at all.
2. **Additives:** up to six, at most three of one kind. Each one strengthens one property of the burst.
3. **Wick:** string. It seals the pot, which becomes an **Incendiary Pot** and can be lit.

| Contents | Fire radius | Fire chance | Burn time | Blast |
| --- | ---: | ---: | ---: | ---: |
| Base | 5 blocks | 70% | 8 s | — |
| Each charcoal | +1.5 blocks | | | |
| Each honeycomb | | | +2 s | |
| Each blaze powder | | +7.5% | | |
| Each gunpowder | | | | +20 kJ |

Fire radius sets the reach of the burst. Creatures within it burn if they are not fully shielded by blocks. Fire chance is the probability of placing fire near the centre; it decreases towards the edge. Gunpowder adds an explosion. The item tooltip lists the contents.

Right-click a sealed pot with flint and steel to light its 10-second fuse. A lit pot bursts on impact or when its fuse expires, including while placed, loaded in a stone thrower or in flight. An unlit thrown pot only shatters on impact.

**In a stone thrower.** Load a sealed pot. Once the arm is wound, right-click the machine with flint and steel, then fire before the fuse expires; a lit pot left in the cup or sling bursts there. A Recruits crew lights its own pots before throwing. An unsealed pot can be loaded, but it just shatters on impact.

**Placed pots** drop whole with their contents when broken by hand or with Silk Touch. Pot-breaking tools and projectiles shatter them into five bricks and their contents. A pot with a complete base filling can also burst when caught by fire, hit by a burning projectile or reached by an explosion, even without a wick. Nearby filled pots can trigger each other.

The onager's pot has a mass of 10 kg; the trebuchet's has a mass of 30 kg. Neither uses the stone payload's kinetic block-fracturing impact. Pots do not stack.

Server owners can change the ingredients and their effects with a datapack; see [Incendiary pots](Data-Pack-Reference#incendiary-pots). The fuse length is `[rules.incendiary].fuseTicks` in the [server config](Server-Configuration).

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
