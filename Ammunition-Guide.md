Siegeworks ammunition ranges from precise kinetic bolts to wide pellet clouds and incendiary area denial. Projectile speed, selected tension and data-pack profiles affect the final result. The values below describe the built-in profiles; they are comparative physical terms, not damage in hearts. See [Ballistics](Ballistics) for the full calculation.

## Choosing a load

| Target | Recommended ammunition |
| --- | --- |
| A single armoured target or a narrow firing lane | Tower Crossbow Bolt, Short Tower Crossbow Bolt or solid cannon shot |
| Wooden cover and light fortifications | Tower Crossbow Bolt or Cannon Ball |
| Heavy walls and clustered defenders | Giant Cannon Ball or trebuchet-thrown Stone |
| Groups in the open | Iron-nugget grapeshot or Stone Grapeshot |
| An area that must remain dangerous | Incendiary Projectile or Explosive Singijeon |
| Cheap sustained Hwacha fire | Standard Singijeon |

## Bolts

| | Tower Crossbow Bolt | Short Tower Crossbow Bolt |
| --- | --- | --- |
| Item | ![Tower Crossbow Bolt](images/items/tower-crossbow-bolt.png) | ![Short Tower Crossbow Bolt](images/items/arcballista-bolt.png) |
| Launcher | Tower Crossbow | Arcballista |
| Stack size | 8 | 16 |
| Base launch speed | 188 blocks/s | 212 blocks/s |
| Mass / penetration | 28 / 1.25 | 16 / 0.85 |
| Block-damage multiplier | 0.45 | 0.25 |
| Armour piercing | 0.75 | 0.55 |

The short bolt is the cheaper, faster-loading mobile option. It can pass through leaves and tagged glass when it retains enough energy. The heavy tower-crossbow bolt hits harder and can additionally pass through planks, wooden doors, trapdoors, fences and fence gates. Both bolts can continue through more than one valid target until their remaining energy becomes too low.

## Gunpowder artillery

### Solid shot

| | Cannon Ball | Giant Cannon Ball |
| --- | --- | --- |
| Item | ![Cannon Ball](images/items/cannon-ball.png) | ![Giant Cannon Ball](images/items/giant-cannon-ball.png) |
| Launcher | Culverin, Serpentine | Mons Meg |
| Stack size | 8 | 2 |
| Base launch speed | 145 / 155 blocks/s | 180 blocks/s |
| Mass / penetration | 52 / 0.95 | 220 / 1.55 |
| Block-damage multiplier | 1.10 | 1.60 |
| Shock radius | 3.3 | 6.3 |
| Base explosion | None | 3.8 |

The Cannon Ball is a kinetic projectile: it damages blocks around its impact, applies nearby shock damage and may keep travelling through penetrable material. The culverin is more mobile; the serpentine launches the same ball faster and with greater base damage.

The Giant Cannon Ball is the heaviest Siegeworks projectile. It combines the best penetration and structural-damage multipliers with a large terminal blast. Its high energy loss while penetrating means it is powerful but does not travel through unlimited layers.

### Iron-nugget grapeshot

![Iron Nugget](images/items/iron-nugget.png)

Field guns load ordinary **Iron Nuggets** instead of a separate grapeshot item. Each loaded nugget produces 2–3 pellets. Loading can be stopped early with the ramrod, trading pellet count for a shorter and cheaper load.

| Gun | Nugget capacity | Full-load pellet count | Spread |
| --- | ---: | ---: | ---: |
| Culverin | 12 | 24–36 | 5.5° |
| Serpentine | 16 | 32–48 | 5.5° |
| Mons Meg | 24 | 48–72 | 7.5° |

The pellets retain the gun's launch speed but have very low mass, penetration and structural damage. Grapeshot is therefore strongest against groups at short or medium range and a poor replacement for solid shot against walls.

## Stone-thrower payloads

### Stone

![Stone](images/items/stone.png)

The vanilla **Stone** item is the general-purpose payload for both stone throwers. The projectile profile comes from the machine rather than the item:

| Launcher | Base speed | Mass / penetration | Block damage | Shock radius | Base explosion |
| --- | ---: | ---: | ---: | ---: | ---: |
| Mangonel | 70 blocks/s | 60 / 0.35 | 0.80 | 4.9 | 1.0 |
| Trebuchet | 86 blocks/s | 90 / 0.55 | 1.90 | 5.7 | 2.6 |

Mangonel stone is mobile short-range artillery. Trebuchet stone is heavier, reaches farther and deals much more structural damage. Selected tension multiplies the launch speed of either machine.

### Stone Grapeshot

![Stone Grapeshot](images/items/grapeshot.png)

One Stone Grapeshot breaks into **48–64 stone pellets** immediately after release. The mangonel uses a 10° spread and the trebuchet an 8° spread. Individual pellets have little penetration or block damage, making this a broad anti-personnel load rather than demolition ammunition. It stacks to 2.

### Incendiary Projectile

![Incendiary Projectile](images/items/fire-projectile.png)

The Incendiary Projectile deals area damage, attempts to place fire across an impact radius of up to 8 blocks and ignites nearby living targets for roughly 6–18 seconds depending on distance. It does not perform the normal stone projectile's kinetic block-breaking impact. It does not stack.

## Hwacha rockets

| | Singijeon | Explosive Singijeon |
| --- | --- | --- |
| Item | ![Singijeon](images/items/singijeon.png) | ![Explosive Singijeon](images/items/explosive-singijeon.png) |
| Stack size | 64 | 64 |
| Direct-hit profile | Mass 1.2, penetration 0.08, armour piercing 0.35 | Same |
| Impact | Direct damage; embeds in blocks | Direct damage, 3.2-block shock radius, limited block damage, fire and knockback |

Standard Singijeons are intended for sustained direct fire and do not damage structures through the normal ballistic block-damage system. Explosive Singijeons keep the same flight and direct-hit profile, then produce a small blast, ignite nearby targets for 5 seconds and may place fire around the impact. A Hwacha can hold up to 70 rockets in any mixture and fires them in their loaded order.

## Fire Arrow

![Fire Arrow](images/items/fire-arrow.png)

Fire Arrows are fired from ordinary bows rather than a siege engine. They travel at **70% of normal arrow speed**. If the shooter carries Flint and Steel, the arrow is ignited for its flight and can set a struck target on fire; without Flint and Steel it behaves as the slower custom arrow. They stack to 64.
