<p align="center">
  <img src="images/engines/battering-ram.png?v=4e1ca056766f" alt="Battering Ram" width="700">
</p>

The battering ram uses a suspended log to strike entities and apply cumulative structural damage to blocks around the point of impact.

## Movement and attack

Up to two direct operators can push the ram. Movement, acceleration and steering scale with the number of active pushers. A draft mount can tow it.

For manual use, dismount everyone and sneak-right-click the ram with an empty hand to release a swing. The ram must finish its recovery before another attack can begin. Automated siege crews can coordinate movement and attacks without leaving their assigned positions.

## Block damage

The strike shares its kinetic energy between the contact area and connected blocks around it. Blocks under the head take the strongest hit; damage decreases sideways. Repeated swings accumulate cracks. Air gaps stop the spread, and the strike does not damage a hidden second layer through an intact front wall.

The engine profile sets `ramImpact.mass`, `width`, `height` and `spread`. Defaults are 3500 kg, a 0.5 × 0.5 m contact area and 1.75 m sideways spread. Speed comes from the swing animation. A wider spread distributes the same energy over more blocks, rather than increasing the strike's total damage.

See [Data Pack Reference](Data-Pack-Reference#ram-impact) to change these values and [Ballistics](Ballistics#terrain-rules) for block protection.

| Property | Value |
| --- | ---: |
| Durability | 150 |
| Direct crew | Up to 2 pushers |
| Movement | Crew-propelled or towed |
| Data ID | `battering_ram` |
