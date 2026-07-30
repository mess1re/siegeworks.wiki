# Construction and Maintenance

## Construction stages

Siegeworks uses the ScrollWright pattern as an ordered list of field-construction stages. Stages are read left-to-right across the bottom row, then continue upward one row at a time.

- The highlighted position shows where to strike.
- The displayed item is the material needed by the current stage.
- Default work is four hammer hits per material.
- One material is removed after each group of four hits.
- Work is accepted only near the current highlighted position.
- The construction hammer loses one durability per accepted hit.

Attack the construction site with the hammer to cancel it. Only the owner or a creative player can cancel. The blueprint is returned; materials already consumed are not refunded.

## Repair

Right-click a completed engine with a construction hammer to open maintenance.

Repair cost is calculated from the engine's blueprint and current missing-health ratio:

```text
item cost = ceil(full blueprint item count * missing health ratio)
```

Every material with a non-zero blueprint count costs at least one item when any repair is needed. Repair restores full durability and damages the hammer once.

Installed siege tower leather is included in the repair recipe. A completed layer adds 50 maximum durability but does not restore current durability when installed.

## Dismantling

Open maintenance, select **Dismantle**, then attack the empty engine with the construction hammer.

- All passengers must leave before dismantling starts.
- Required hits are half the blueprint's normal construction work, rounded up.
- Hits have a five-tick cooldown.
- Each accepted hit damages the hammer once.
- Dismantling can be cancelled from the maintenance screen before completion.

The refund depends on current durability:

```text
refund = floor(full blueprint item count * health ratio * 0.5)
```

Items whose calculated refund is zero are omitted.

Siege tower leather is included in the refund calculation. It does not increase the required dismantling hits. To recover the exact materials without the dismantling penalty, sneak-right-click the tower with shears; the upper layer is removed before the lower layer.

## Siege engineer automation

With Villager Recruits installed, the **Siege Commands** category can assign one selected siege engineer to **Repair** or **Dismantle** the targeted engine.

- The engineer must have a construction hammer.
- Repair materials are taken from the engineer inventory, then from its assigned supply container when available.
- Dismantling requires an empty engine.
- **Cancel work** stops the current construction or maintenance assignment.

See [Villager Recruits Compatibility](Villager-Recruits-Compatibility#engineer-maintenance) for the command workflow.

## Engine damage

By default, siege engines accept explosions, vindicator attacks, attacks made with vanilla axes, and direct hits from Siegeworks ballista bolts. Ballista and arcballista bolts deal 45% of their normal direct damage to siege engines. Ordinary player attacks with other items and other normal projectiles are ignored. Creative players can remove an engine directly.

The accepted damage sources are data-driven; see [Data Pack Reference](Data-Pack-Reference#engine-definitions).
