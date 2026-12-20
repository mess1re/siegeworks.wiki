## Villager Recruits

[Villager Recruits](https://modrinth.com/mod/villager-recruits) is optional. Siege engineers can build, crew, supply, repair and dismantle machines.

- **Forge 1.20.1** supports Villager Recruits 1.15.2 through 1.15.x.
- **NeoForge 1.21.1** supports the official Villager Recruits 1.15.2 release starting with Siegeworks 0.1.0-beta.12.
- **Fabric 1.20.1 and 1.21.1** use the [Recruits multiloader port](https://github.com/mess1re/recruits/tree/stonecutter-multiloader).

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

### Firearms

Put the [firearm](Handheld-Firearms) in the recruit’s main hand and enable ranged combat. Give each shooter a Powder Flask and a Firearm Ramrod. A rod stored in the arquebus works too.

| Weapon | Ammunition | Tool | Recruit firing range |
| --- | --- | --- | --- |
| Arquebus | 15 mm iron balls | Wheellock Spanner | 64 blocks |
| Hand Cannon | 20 mm iron balls | Flint and Steel | 48 blocks |

When all flasks are empty, the recruit refills one with Black Powder from their own inventory. The engineer’s supply chest serves the siege engine. Keep spare powder and balls on the shooter.

Bowmen, crossbowmen and siege engineers can fire at an assigned point. The order takes priority over individual targets. Move the group into range first and keep friendly troops clear of the line of fire.

## Recruits RTS Command

Siegeworks 0.1.0-beta.12 supports tactical map orders on Forge 1.20.1 and NeoForge 1.21.1. Install [Recruits RTS Command](https://github.com/mess1re/recruitsrtscommand) 0.1.0-beta.4 or newer and [Architectury API](https://modrinth.com/mod/architectury-api) alongside Villager Recruits on the client and server.

Right-click a machine marker to see which orders are available. Depending on the engine and its crew, you can assign operators, choose ammunition, order repairs, lower a bridge or relocate a ladder.

Enemy machines appear within 64 blocks of you or one of your recruits. Their crew and status stay hidden. You can recall your recruits from an enemy machine or **Capture** it once everyone is off.

### Fire zones

Select a crewed artillery piece or [recruits carrying firearms](#firearms). Press **F** and drag with the right mouse button from the centre of the target area to its edge. Press **K** to cease fire. The Siegeworks server config limits the radius for artillery.

For a single target position, use the Recruits command screen without RTS Command. Press **F1** in RTS mode for map controls or see [Fire zones](https://github.com/mess1re/recruitsrtscommand/wiki/Fire-zones) for shapes and shortcuts.

## Better Combat

The [Forked Pole](Forked-Pole) supplies weapon attributes inheriting from Better Combat's spear. Better Combat is optional; the pole can push ladders without it.

[Handheld firearms](Handheld-Firearms) keep their loading and firing controls with Better Combat installed.

## Epic Fight

The Forked Pole has an Epic Fight weapon capability. The hand cannon and arquebus have dedicated Epic Fight carry, aim, loading and firing animations using its player skeleton. Their loading materials and firing controls are the same as without Epic Fight.

Siege ladders retain their climbing and carrying poses while Epic Fight is active.

## Dynamic lighting

Install [Sodium Dynamic Lights](https://modrinth.com/mod/sodium-dynamic-lights) on the client for muzzle flashes, burning fuses and rockets. Fabric and NeoForge also support [LambDynamicLights](https://modrinth.com/mod/lambdynamiclights). Siegeworks prefers LambDynamicLights when both are installed.

To keep the flame on each singijeon but turn off the light cast by volleys and rockets, set `hwachaLights = false` under `[effects]` in `config/siegeworks-client.toml`.

## Knockdowns

Heavy impacts push nearby creatures. For ragdoll reactions, use Visceral on Forge 1.20.1 or Sable Ragdolls on NeoForge 1.21.1.

## Hybrid servers

This release includes compatibility fixes for Mohist and Arclight. Use a hybrid build matching the mod's Minecraft version and loader. These fixes do not imply support for every hybrid fork or plugin combination.

## Ladder-pushing weapons

Other weapons can push a ladder off a wall if they belong to `#siegeworks:ladder_pushers` or add enough entity reach to the player. The default extra-reach threshold is one block; see [Ladder pushing settings](Server-Configuration#ladder-pushing). A weapon's visual length alone does not make it eligible.

## Server API

Register listeners from `me.mss1r.siegeworks.api` during mod initialization.

- `SiegeEvents.FIRE_CHECK` and `CAPTURE_CHECK` let you call `request.deny()` before the action. During capture, `request.action().owner()` is the previous owner. The actor can be a recruit.
- `PLACED`, `FIRED`, `CAPTURED` and `DESTROYED` report actions. `FIRED` runs once for an entire volley and also covers ram swings. Use Axiomata's `BlueprintEvents.BUILT` for construction completion.
- `PROJECTILE_IMPACT` reports each resolved contact with the hit, incoming and outgoing velocity in blocks per tick and an outcome of `RICOCHET`, `PENETRATED`, `EMBEDDED` or `STOPPED`. `RICOCHET` also has a dedicated listener. Subscribe to one of the two when counting bounces.

For example, to deny captures of machines belonging to a protected owner, register this check with your own `isProtected` predicate.

```java
SiegeEvents.CAPTURE_CHECK.register(request -> {
    var owner = request.action().owner();
    if (owner != null && isProtected(owner)) {
        request.deny();
    }
});
```

Use `SiegeRelations.register` to resolve the relationship between actor and owner UUIDs. Return `DEFAULT` to defer to teams and alliances. If several mods answer, `HOSTILE` takes priority over `NEUTRAL`, then `FRIENDLY`.

To protect individual blocks, use [Axiomata's BlockDamagePolicy](https://github.com/mess1re/axiomata/wiki/Developer-Integration#block-protection). A single shot can hit several blocks after leaving the launcher.
