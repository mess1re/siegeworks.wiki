## Construction

Every machine blueprint defines an ordered set of named sections. The highlighted section is the only part that currently accepts work.

- Hold the requested material in your inventory.
- Right-click the highlight with a construction hammer.
- Accepted hits damage the hammer and advance that section.
- A section's materials are taken on its first accepted hit.

Sneak-right-click with the hammer to undo work. Unfinished work on the current section is cleared first and its materials are returned; repeated use takes finished sections down one by one and returns their materials. Undoing a construction with nothing built removes it; the blueprint used to start it is not returned.

A [Siege Ladder](Siege-Ladder) can be finished early: sneak-attack it with the hammer after any section.

## Repair

Right-click a completed machine with a construction hammer to open maintenance. Repair cost follows the materials in its blueprint and the proportion of missing durability. A successful repair restores the machine completely and damages the hammer once. Where the blueprint accepts a group of items, such as any logs, repair accepts any item of that group too.

Installed leather coverings on a siege tower become part of its repair cost.

## Dismantling

Open maintenance, choose **Dismantle**, then strike the empty machine with the construction hammer until the work is complete.

- All passengers and draft mounts must leave first.
- Every accepted hit damages the hammer.
- The returned materials depend on the machine's remaining durability and are lower than the original construction cost. A group of items comes back as oak: oak logs for any logs, oak planks for any planks.
- Dismantling can be cancelled from the maintenance screen before completion.

Siege tower coverings can instead be removed with shears to recover the exact leather used. The upper covering is removed before the lower one.

## Automated work

With Villager Recruits installed, a siege engineer can build, repair or dismantle a machine using its own inventory and an assigned nearby supply container. See [Integrations](Integrations).
