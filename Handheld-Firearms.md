**Siegeworks beta.12**

| Hand Cannon | Arquebus |
| :---: | :---: |
| <img src="images/equipment/hand-cannon.png?v=9073430cf9b3" alt="Hand Cannon" width="370"> | <img src="images/equipment/arquebus.png?v=dc12c3c2f613" alt="Wheellock Arquebus" width="370"> |
| 20 mm iron balls · Flint and Steel | 15 mm iron balls · [Wheellock Spanner](Items-and-Recipes#wheellock-spanner) |

Both weapons require a filled [Powder Flask](#powder-flasks) and the small [Firearm Ramrod](Items-and-Recipes#firearm-ramrod).

## Making a firearm

Draw the weapon's blueprint at the drawing table. Use the completed blueprint to open its assembly screen, bring the listed materials in your inventory and assemble the weapon. This consumes the blueprint; handheld weapons are assembled as items rather than built as machines in the world.

| Weapon | Base materials (Clean drawing) |
| --- | --- |
| Hand Cannon | 1 Barrel, 2 Planks, 4 Iron Nuggets |
| Arquebus | 1 Barrel, 2 Planks, 2 Iron Nuggets, 2 Copper Ingots, 1 Wheellock |

Drawing quality can change material counts. Check the assembly screen for the cost of your blueprint.

See the [Wheellock](Items-and-Recipes#wheellock) and [Firearm Ramrod](Items-and-Recipes#firearm-ramrod) recipes for their crafting layouts.

## Loading

Hold the firearm in your main hand and hold **Use** (right-click by default). Keep the matching [iron balls](Casting-Table), Firearm Ramrod and any tools in your off hand or hotbar. The action bar shows what you need next. The Cannon Rammer does not fit.

- **Hand Cannon** — Keep holding Use after the ramrod stage to prime the touch hole. Have Flint and Steel ready for the shot.
- **Arquebus** — After the ramrod stage the game looks for a [Wheellock Spanner](Items-and-Recipes#wheellock-spanner). Keep holding Use to wind, prime and set the lock. Each completed wind costs one point of the spanner's 512 durability. No String or Flint and Steel is needed.

## Powder flasks

One shot costs **one charge**, including priming. A [Powder Flask](Items-and-Recipes#powder-flask) turns each item into two charges, so eight items fill a flask for 16 shots.

1. Hold the flask and right-click to open it.
2. In your inventory, pick up Black Powder and right-click the open flask. Right-click it with an empty cursor to withdraw whole items.
3. Right-click with the flask in hand to close it. You can load from a closed flask anywhere in your inventory.

A flask in your off hand takes priority if it has a charge left.

## Storing a ramrod

Hold the Arquebus in your main hand and the Firearm Ramrod in your off hand. **Sneak and hold Use** to stow it. Repeat with an empty off hand to take it back. The stored rod is used automatically and keeps its durability and enchantments. The Hand Cannon needs a separate rod.

## Aiming and firing

Hold **Use** with a loaded firearm to aim. Press **Jump** (Space by default) while aiming to shoot.

The Arquebus fires immediately. With the Hand Cannon, keep aiming through the 1.6-second ignition delay. Flint and Steel can be in your off hand or hotbar.

## Weapon differences

| Property | Hand Cannon | Arquebus |
| --- | ---: | ---: |
| Calibre | 20 mm | 15 mm |
| Muzzle velocity | 220 m/s | 400 m/s |
| Base direct-hit damage | 40 HP | 50 HP |
| Durability | 160 | 128 |
| Full loading cycle at 20 TPS | 15.1 s | 18.15 s |

Loading times assume all supplies are ready and exclude aiming, ignition and recovery.

Both weapons can be repaired with Iron Ingots at an anvil. The Firearm Ramrod has 256 durability. Damage depends on impact speed and protection. See [Ballistics](Ballistics) and [Integrations](Integrations) for shield hits and combat mod support. For recruit equipment, range and orders, see [Recruits with firearms](Integrations#firearms).


<details>
<summary>Playing beta.11? The arquebus still uses a match.</summary>

**Arquebus:** supply String to fit a match, then Flint and Steel to light it. This can be done before or after loading. A lit match fires the loaded weapon when the jump key is pressed, without the hand cannon's ignition delay. One match lasts for **16 shots**. Sneak and hold use with an empty off hand to extinguish it; submerging the weapon also puts it out. An extinguished match can be relit.

</details>
