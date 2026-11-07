## Villager Recruits

[Villager Recruits](https://modrinth.com/mod/villager-recruits) is optional. On Forge 1.20.1, Siegeworks supports versions from 1.15.2 up to, but not including, 1.16.0. NeoForge and Fabric integration is built against the [Recruits multiloader port](https://github.com/mess1re/recruits/tree/stonecutter-multiloader); compatibility with other unofficial ports is not guaranteed. Siege engineers can build, crew, supply, repair and dismantle machines.

The Recruits command screen gains a **Siege Commands** category. When groups are selected, buttons appear for the types of siege engines currently operated by those groups. Pick a type to command all matching crews without looking at each machine.

Looking directly at a machine adds commands that need a specific target, such as assigning or returning a crew, repairing or dismantling the machine, and picking up a siege ladder. The category can also:

- assign engineers as operators and regular recruits as pushers or passengers;
- attack a position, hold fire or fire at will;
- order battering rams to attack a position, attack on their own or stand; a crewed ram stands until ordered to attack;
- choose automatic, standard, explosive or incendiary ammunition; Hwacha standard and explosive loads are So-singijeons and Jung-singijeons;
- assign a nearby loaded container as a supply point;
- build from the blueprint in the player's off hand;
- repair or dismantle a machine;
- pick up and redeploy unused siege ladders;
- control the siege tower bridge and move groups into or out of the tower.

Engineers first use their own inventory, then an assigned supply container within 16 blocks of the machine or construction site. A container inside a Recruits claim is only used while the claim lets the engineer's faction open it.

Interact with the seated recruit to open their usual menu or inventory. The machine's geometry does not prevent selecting its operator.

A move order takes a crewed machine to its destination even under fire. Once there, or when it cannot get any closer, the crew fights; following its commander or holding a position gives way to fighting. After building, repairing, dismantling or moving a ladder, recruits go back to the follow order they had before.

Orders only reach machines of the commander's side. Ordering a crew onto an enemy machine left without its crew sends an engineer to [capture](Ownership-and-Capture#capture) it. Factions allied through Recruits diplomacy share their machines.

### Siege tower crews

The tower has one driver, five external pushing positions and 35 interior recruit seats. By default, at least two active members of the movement crew are required. Speed rises with crew size until all six positions are occupied.

A crew assignment fills the driver and external pushing positions before the interior passenger seats. The driver must be a siege engineer; regular recruits can fill the pushing positions. When the tower is towed, recruits use the draft mounts and interior seats instead.

An unload order lowers the drawbridge when there is a landing surface ahead, then moves the selected groups across it. Recruits from other groups stay aboard. The bridge does not raise automatically while recruits are still standing on it.

A return order reserves an interior seat for each recruit. A recruit on the wall walks to an accessible bridge edge, crosses the open bridge and boards at the tower entrance. Recruits already on the bridge cross directly; touching the tower's side or the underside of the bridge does not board them. Closing the bridge or moving the tower cancels an active crossing. Recruits returning from ground level use normal boarding instead.

Recruits can also use deployed siege ladders in either direction. Opposing flows enter one direction at a time.

## Recruits RTS Command

[Recruits RTS Command](https://github.com/mess1re/recruitsrtscommand) adds map-based group selection and orders for compatible Recruits units. With Siegeworks installed, machine markers expose the actions supported by their current state: crew changes, loading policy, fire orders, maintenance, bridge control and ladder relocation. Machines of other sides appear only within 64 blocks of the player or one of their recruits, without their crew or state. They show only a **Capture** action, available while the machine has no crew aboard, and a way to call back the player's own men from it.

The maximum artillery fire-zone radius is controlled by the Siegeworks server configuration.

Select a fire zone on the RTS map to order artillery to cover an area. Open the map and enable RTS mode, then press `F1` to view its controls; outside the map, vanilla `F1` only hides the HUD. See the [RTS Command wiki](https://github.com/mess1re/recruitsrtscommand/wiki) for selection and map shortcuts.

RTS Command is not required for firing at a single position through the Recruits command screen. It adds map selection and fire zones. RTS Command is available for Forge 1.20.1.

## Better Combat

The [Forked Pole](Forked-Pole) supplies weapon attributes inheriting from Better Combat's spear. Better Combat is optional; the pole can push ladders without it.

[Handheld firearms](Handheld-Firearms) keep their loading and firing controls with Better Combat installed.

## Epic Fight

The Forked Pole has an Epic Fight weapon capability. The hand cannon and arquebus have dedicated Epic Fight carry, aim, loading and firing animations using its player skeleton. Their loading materials and firing controls are the same as without Epic Fight.

Siege ladders retain their climbing and carrying poses while Epic Fight is active. This integration does not supply a new set of operator poses for every siege machine.

## Hybrid servers

This release includes compatibility fixes for Mohist and Arclight. Use a hybrid build matching the mod's Minecraft version and loader. These fixes do not imply support for every hybrid fork or plugin combination.

## Ladder-pushing weapons

Other weapons can push a ladder off a wall if they belong to `#siegeworks:ladder_pushers` or add enough entity reach to the player. The default extra-reach threshold is one block; see [Ladder pushing settings](Server-Configuration#ladder-pushing). A weapon's visual length alone does not make it eligible.
