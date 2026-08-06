# Ammunition and Loading

## Manual loading rules

Right-click the engine with the item requested by the action-bar message. A stage completes only if:

- the same player remains alive;
- the player stays within nine blocks;
- the engine remains on the same stage;
- the same required item remains in the selected hand at completion.

Moving away cancels only the active timed action. Previously completed stages remain loaded. Consumable items are removed when their stage completes. Ramrods and flint and steel are not consumed, but lose one durability.

Only one player can work on an engine at a time. Right-clicking during an active stage displays its progress or reports that another player is working.

The operator can continue loading supported artillery while mounted by right-clicking with the item required for the current stage.

## Ammunition

| Ammunition | Used by | Effect |
| --- | --- | --- |
| Ballista bolt | Ballista | Heavy kinetic bolt with high entity damage and penetration |
| Short ballista bolt | Arcballista | Faster, lighter kinetic bolt |
| Cannon ball | Cannon, ribauldequin projectile | Kinetic penetration, block damage and impact shock |
| Giant cannon ball | Mons Meg | Very heavy penetrator with a large terminal impact |
| Keg of gunpowder | Cannon | Impact explosion and 56 shrapnel fragments |
| Barrel of gunpowder | Mons Meg | Large impact explosion and 112 shrapnel fragments |
| Incendiary projectile | Mangonel, trebuchet | Spreads fire at impact |
| Singijeon | Hwacha | Rocket-assisted direct projectile; embeds in blocks after impact |
| Explosive singijeon | Hwacha | Direct hit followed by a small blast, fire and impact effects |
| 9 rotten flesh | Trebuchet | Creates a poison cloud |
| Supported stone block | Mangonel, trebuchet | Breaks and damages blocks |

Supported stone blocks are stone, cobblestone, mossy cobblestone, deepslate, cobbled deepslate, blackstone, andesite, diorite, granite, tuff, calcite and dripstone block.

## Ammunition recipes

| Output | Ingredients |
| --- | --- |
| 2 short ballista bolts | Iron nugget, stick, feather in a vertical shaped recipe |
| 1 ballista bolt | Iron ingot, Siegeworks beam, feather in a vertical shaped recipe |
| 4 singijeons | Paper, stick, iron nugget and gunpowder |
| 4 explosive singijeons | 4 singijeons and Siegeworks black powder |

## Fire arrows

Fire arrows work as bow ammunition. They launch at 70% of normal arrow velocity. If the shooter carries flint and steel anywhere in the inventory, the fired arrow is ignited for 20 seconds.

## Shot power

Ballistae, mangonels and trebuchets store a power value from `0.2` to `1.1`. The launch velocity is:

```text
velocity in blocks/tick = projectileSpeed / 20 * shotPower
```

Higher power increases range and the speed-dependent parts of penetration, entity damage, shock and explosion strength.
