Siege ladders provide a physical route over walls for players and compatible NPCs. A ladder is crafted to length at the crafting table, up to four sections, and carried by hand to where it is needed.

| 4 sections | 3 sections | 2 sections |
| --- | --- | --- |
| <img src="images/states/siege-ladder-4-sections.png" alt="Four-section siege ladder" height="420"> | <img src="images/states/siege-ladder-3-sections.png" alt="Three-section siege ladder" height="330"> | <img src="images/states/siege-ladder-2-sections.png" alt="Two-section siege ladder" height="230"> |

<a id="building"></a>

## Crafting

1. Craft a **Siege Ladder** base from six logs of any type and three sticks; see [Items and Recipes](Items-and-Recipes#recipes).
2. To add a section, craft the same pattern with the ladder in place of the bottom middle stick: six logs and two sticks around it. Repeat up to four sections.

Right-click the ground with a ladder item to place it. Repairs and dismantling cost what its crafts took.

## Deployment

After placement, the ladder waits briefly and then tips forward, falling as one rigid pole: it comes to rest against what it meets, pivots over a ledge and slides off it, and its foot may kick up a little when the top strikes the ground. Walk onto the rungs to climb; the collision and climbing path follow the ladder's actual angle.

<p align="center">
  <img src="images/states/siege-ladder-leaning.png" alt="Deployed siege ladder" height="420">
</p>

## Carrying

Sneak-right-click a finished ladder within reach with an empty hand to take it up. A ladder of up to two sections is carried level over your head; a longer one is held two thirds up with its foot dragging behind. Sneak-right-click again to set it down upright in front of you; it then tips onto whatever is ahead.

While carrying, both hands are busy: you cannot use items, attack or sprint, and every part of the ladder slows you a little. Damage does not make you drop it. If you die, it falls from where it was; if you log out, it leaves with you and is back in your hands when you return.

A ladder cannot be taken up while someone is on it or during dismantling. The owner's team and allied Recruits factions may move it; enemies may not. Recruits relocate ladders as items, keeping their sections, durability and name.

## Pushing a ladder off a wall

Stand on the wall near the ladder's top, aim at a reachable rail or rung and hold use with a **[Forked Pole / Рогатина](Forked-Pole)**. Keep bracing until the ladder goes over. Releasing early lets it fall back against the wall. The contact must be visible and within the weapon's interaction reach.

The default base time is 1.5 seconds before adding the effects of lean and climbers. Pushing at the tip of a ladder leaning 45° from vertical takes 3 seconds when empty, or 4.5 seconds with one climber. A lower contact takes longer because it gives less leverage. These values are in [Server Configuration](Server-Configuration#ladder-pushing).

Long weapons from other mods can also push ladders if they have enough extra entity reach, or belong to `#siegeworks:ladder_pushers`. The pole's recipe uses two sticks, one iron ingot and two iron nuggets; see [Items and Recipes](Items-and-Recipes).

| Property | Value |
| --- | ---: |
| Durability | 90 |
| Sections | 0–4 |
| Nominal length | 3 / 6 / 9 / 12 / 15 blocks |
| Deployment delay | 35 ticks |
| Maximum lean | 89° |
| Movement | Tips into position; otherwise carried by hand |
| Data ID | `siege_ladder` |
