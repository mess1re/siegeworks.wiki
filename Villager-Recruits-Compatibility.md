# Villager Recruits Compatibility

[Villager Recruits](https://modrinth.com/mod/villager-recruits) is optional. When installed, siege engineers can operate Siegeworks machines and the Recruits command screen gains a **Siege Commands** category.

## Assign a crew

1. Select one or more active Recruits groups.
2. Aim at a Siegeworks machine and open the Recruits command screen.
3. Open **Siege Commands** and choose **Crew engine**.

A siege engineer takes the operator position. Use **Leave engine** to remove selected engineers and tower pushers, or **Return** to send selected groups back to their assigned machines.

## Engineer construction

1. Put a Siegeworks blueprint in your off hand.
2. Select a group containing a free siege engineer with a construction hammer in its inventory.
3. Aim at the ground, open **Siege Commands**, and choose **Build**.

One blueprint assigns one engineer and creates one normal ScrollWright construction site. The engineer equips its hammer, walks between the highlighted stages, and consumes the same materials as a player. Materials are taken from the engineer inventory first and then from its assigned supply container when that container is loaded and within 16 blocks of the construction site.

Use **Cancel work** on the selected group to stop its current construction assignment. The site remains available for manual work or reassignment.

## Engineer maintenance

Aim at a completed engine and use:

| Command | Effect |
| --- | --- |
| **Repair** | Send one selected siege engineer with a construction hammer to repair the engine |
| **Dismantle** | Send one selected siege engineer to dismantle an empty engine |
| **Cancel work** | Cancel construction, repair, dismantling or ladder relocation assigned to selected recruits |

Repair materials come from the engineer inventory or its assigned supply container. Automated dismantling follows the normal dismantling rules and returns materials according to the engine's remaining durability.

## Artillery commands

| Command | Effect |
| --- | --- |
| **Attack position** | Repeatedly engage the targeted block position |
| **Stop attack** | Stop strategic and automatic fire |
| **Fire at will** | Automatically engage valid hostile targets |
| **Ammo: Auto** | Use the first compatible ammunition available |
| **Standard** | Use solid shot or stone ammunition |
| **Explosive** | Use powder kegs or barrels |
| **Incendiary** | Use incendiary projectiles |
| **Set supplies** | Use the targeted container as an ammunition and construction-material source |

An engineer checks its own inventory first, then the assigned supply container. The container must remain loaded and within 16 blocks of the operated machine or construction site.

### Fire zones on the world map

The Recruits world map shows the average position, icon, name and size of each nearby commandable group.

1. Click a group marker to select it. Shift-click toggles another group; Shift-drag selects several markers.
2. Hold Control and drag from the center to the edge of the desired circular fire zone.
3. Siege engineers from the selected groups that are currently operating artillery begin attacking positions distributed across that zone.

The server accepts zones only within 200 blocks, in a loaded chunk, and only for groups the player can command. The maximum radius defaults to 64 blocks. Troop markers can be hidden from the map settings panel.

## Siege tower crews

Aim directly at a siege tower to access its crew commands.

| Command | Effect |
| --- | --- |
| **Board tower** | Assign one selected siege engineer as driver and place other selected recruits inside |
| **Push tower** | Assign selected regular recruits to the six rear pushing positions |
| **Unload tower** | Lower the bridge and unload interior recruits from the selected groups |
| **Return** | Send previously assigned recruits back through the lowered bridge and into the tower |
| **Lower bridge** | Keep the bridge lowered while the tower is stationary |
| **Raise bridge** | Keep the bridge raised |
| **Bridge: Auto** | Let the engineer manage the bridge automatically |

The driver remains at the controls during unloading. Recruits leave only when the deployed bridge reaches a safe surface, then walk across the ramp before resuming their movement order.

By default, the tower needs two active crew members to move. Speed and steering increase with crew size until the driver and all six pushers are present. These values are configurable under `[engines.siege_tower.crew]`; see [Server Configuration](Server-Configuration#siege-tower-crew).

## Siege ladders

Movement orders automatically route recruits over a deployed siege ladder when the destination requires a meaningful elevation change. Recruits queue at stable positions, enter the ladder in the same-direction flow, and continue onto the upper or lower surface before resuming the original order.

Opposite directions do not enter simultaneously. Recruits leave the ladder onto a nearby supported standing position before resuming normal pathfinding.

### Relocate a ladder

1. Aim at an empty siege ladder and choose **Pick up ladder**.
2. The nearest free recruit in the selected groups walks to it and stores it in their inventory.
3. Aim at a solid ground block and choose **Place ladder**.
4. The recruit carries it to the selected block and deploys it in the direction you were facing.

The ladder keeps its section count, durability and custom name. It cannot be picked up while recruits are using it or while it is being dismantled. A carried ladder can also be removed from the recruit inventory and placed manually.
