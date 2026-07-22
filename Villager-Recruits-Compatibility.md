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

Use **Leave engine** on the selected group to stop its current construction assignment. The site remains available for manual work or reassignment.

## Artillery commands

| Command | Effect |
| --- | --- |
| **Fire position** | Repeatedly engage the targeted block position |
| **Hold fire** | Stop strategic and automatic fire |
| **Fire at will** | Automatically engage valid hostile targets |
| **Ammo: Auto** | Use the first compatible ammunition available |
| **Standard** | Use solid shot or stone ammunition |
| **Explosive** | Use powder kegs or barrels |
| **Incendiary** | Use incendiary projectiles |
| **Set supplies** | Use the targeted container as an ammunition and construction-material source |

An engineer checks its own inventory first, then the assigned supply container. The container must remain loaded and within 16 blocks of the operated machine or construction site.

## Siege tower crews

Aim directly at a siege tower to access its crew commands.

| Command | Effect |
| --- | --- |
| **Board tower** | Assign one selected siege engineer as driver and place other selected recruits inside |
| **Push tower** | Assign selected regular recruits to the six rear pushing positions |
| **Unload tower** | Lower the bridge and unload interior recruits from the selected groups |
| **Lower bridge** | Keep the bridge lowered while the tower is stationary |
| **Raise bridge** | Keep the bridge raised |
| **Bridge: Auto** | Let the engineer manage the bridge automatically |

The driver remains at the controls during unloading. Recruits leave only when the deployed bridge reaches a safe surface, then walk across the ramp before resuming their movement order.

By default, the tower needs two active crew members to move. Speed and steering increase with crew size until the driver and all six pushers are present. These values are configurable under `[engines.siege_tower.crew]`; see [Server Configuration](Server-Configuration#siege-tower-crew).

## Siege ladders

Movement orders automatically route recruits over a deployed siege ladder when the destination requires a meaningful elevation change. Recruits queue at stable positions, enter the ladder in the same-direction flow, and continue onto the upper or lower surface before resuming the original order.

Opposite directions do not enter simultaneously. Recruits leave the ladder onto a nearby supported standing position before resuming normal pathfinding.
