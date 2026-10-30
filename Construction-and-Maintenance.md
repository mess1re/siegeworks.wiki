## Construction

Every machine blueprint defines an ordered set of named sections. The highlighted section is the only part that currently accepts work.

- Hold the requested material in your inventory.
- Right-click the highlight with a construction hammer.
- Accepted hits damage the hammer and advance that section.
- A section's materials are taken on its first accepted hit.

Sneak-right-click with the hammer to undo work. Unfinished work on the current section is cleared first and its materials are returned; repeated use takes finished sections down one by one and returns their materials. Undoing a construction with nothing built removes it; the blueprint used to start it is not returned.

A blueprint can place its machine on the ground or on the solid surface of another machine or structure using Axiomata collision geometry. That support carries the machine while it is built and afterwards. Deployment items place finished machines on these surfaces the same way.

The parts already built are solid: they can be walked on and climbed, and ropes appear once both of their ends stand. Only a player holding a construction hammer sees the sections still to come and the stage sign. Only the owner's side can build or take apart a site.

A site is as sturdy as it is built. Its durability follows the construction work done, from a tenth of the finished machine's for a bare site. A destroyed site leaves a quarter of what its built sections took and half of what was paid for the section under way; a destroyed machine leaves a quarter of what it is made of.

## Repair

Right-click a completed machine with a construction hammer to open maintenance. Repair cost follows the materials in its blueprint and the proportion of missing durability. A successful repair restores the machine completely and damages the hammer once. Where the blueprint accepts a group of items, such as any logs, repair accepts any item of that group too.

Installed leather coverings on a siege tower become part of its repair cost.

## Fire

Wooden machines keep burning until rain, water or a bucket of water puts the fire out: right-click a burning machine with a water bucket. A burning machine loses 1.5% of its durability each second; cannon carriages burn at half that. Waxed machines use the same burning rules. A siege tower with a completed leather covering is fireproof. The rate is the engine profile's `burnRate`; see [Data Pack Reference](Data-Pack-Reference#engine-profiles).

## Weathering and wax

A finished machine left under the open sky weathers after 20 in-game days, twice as fast while it rains on it. Time under a roof does not count. Its wood fades to grey and it loses 35% of its maximum durability, never dropping below 1. A machine weathers once; it does not fade further.

A repair that restores at least 35% of its durability makes a weathered machine fresh again. Repairing a machine right after it has weathered always does.

Honeycomb waxes a machine for good, so it never weathers and takes on a richer finish. Right-click the machine with honeycomb; it takes as much as it still needs from the stack, and wax can be added a few at a time.

| Machine | Honeycomb |
| --- | ---: |
| Culverin, Serpentine, Tower Crossbow | 6 |
| Arcballista, Hwacha | 8 |
| Mons Meg | 16 |

Other machines cannot be waxed. Weathered wood does not take wax: repair the machine first. Wax is never removed and is not returned by dismantling.

Copper ingots give a culverin or serpentine a bronze barrel, for its looks only: 12 for a culverin, 16 for a serpentine, added like wax. A bronze barrel darkens like the wood when the machine weathers and shines when it is waxed.

| Fresh | Weathered | Waxed |
| --- | --- | --- |
| <img src="images/states/culverin-fresh.png" alt="Fresh culverin" width="260"> | <img src="images/states/culverin-weathered.png" alt="Weathered culverin" width="260"> | <img src="images/states/culverin-waxed.png" alt="Waxed culverin" width="260"> |

| Bronze barrel | Bronze barrel, waxed |
| --- | --- |
| <img src="images/states/culverin-bronze.png" alt="Culverin with a bronze barrel" width="260"> | <img src="images/states/culverin-bronze-waxed.png" alt="Waxed culverin with a bronze barrel" width="260"> |

The maintenance screen shows whether a machine is fresh, weathered or waxed, and how much wax and copper it has so far. The pace and the durability lost are server settings; see [Server Configuration](Server-Configuration#weathering).

## Dismantling

Open maintenance, choose **Dismantle**, then strike the empty machine with the construction hammer until the work is complete.

- All passengers and draft mounts must leave first.
- Every accepted hit damages the hammer.
- The returned materials depend on the machine's remaining durability and are lower than the original construction cost. Bundled blueprints return oak logs and planks for their wood tags; custom blueprints can choose return items through their `returns` map.
- Dismantling can be cancelled from the maintenance screen before completion.

Siege tower coverings can instead be removed with shears to recover the exact leather used. The upper covering is removed before the lower one.

## Automated work

With Villager Recruits installed, a siege engineer can build, repair or dismantle a machine using its own inventory and an assigned nearby supply container. See [Integrations](Integrations).
