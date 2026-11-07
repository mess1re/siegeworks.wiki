<p align="center">
  <img src="images/items/forked-pole-detail.png" alt="Forked Pole" width="192">
</p>

The **Forked Pole** is a long-reaching weapon and a tool for pushing [siege ladders](Siege-Ladder) off a wall.

## Crafting

Use one iron ingot, two iron nuggets and two sticks. Place the ingot in the upper-right corner, the sticks in the centre and lower-left slots, and the nuggets immediately left of and below the ingot. The recipe produces one pole.

<table>
  <tr><td></td><td><img src="images/recipes/forked-pole/iron-nugget.png" alt="Iron Nugget" width="48" height="48"></td><td><img src="images/recipes/forked-pole/iron-ingot.png" alt="Iron Ingot" width="48" height="48"></td></tr>
  <tr><td></td><td><img src="images/recipes/forked-pole/stick.png" alt="Stick" width="48" height="48"></td><td><img src="images/recipes/forked-pole/iron-nugget.png" alt="Iron Nugget" width="48" height="48"></td></tr>
  <tr><td><img src="images/recipes/forked-pole/stick.png" alt="Stick" width="48" height="48"></td><td></td><td></td></tr>
</table>

## Pushing a ladder

1. Stand on the wall near the upper end of a deployed ladder.
2. Aim at a reachable rail or rung from the wall, hold the pole and hold use (right mouse button by default). You need a clear line of sight to that contact.
3. Keep bracing until the ladder goes over. Progress appears in the action bar.

The top eases away from the wall while you brace. Releasing early stops the push and lets the ladder fall back. A completed push uses one durability point. Bracing by several players does not pool their progress.

The default base time is 1.5 seconds, increased by the ladder's lean and the number of climbers on it. At the tip, a ladder leaning 45° from vertical takes 3 seconds when empty, or 4.5 seconds with one climber. Bracing lower down gives less leverage and takes longer. These are game-time durations at normal tick rate.

The player must be on the wall side near the top; using the pole from the ground at the foot does not push the ladder off. See [Ladder pushing settings](Server-Configuration#ladder-pushing) for server adjustments.

## As a weapon

Hold it in the main hand to receive its attack and reach attributes. With [Better Combat](Integrations#better-combat) installed, it uses that mod's spear weapon attributes. [Epic Fight](Integrations#epic-fight) supplies its combat animations when that integration is active.

| Property | Default |
| --- | ---: |
| Total attack damage with normal player base attributes | 5 |
| Attack speed | 1 attack/second |
| Additional entity reach | 1 block |
| Durability | 64 |
| Maximum stack | 1 |
| Item ID | `siegeworks:forked_pole` |

## Other ladder-pushing tools

Items in `#siegeworks:ladder_pushers` can push ladders too; the forked pole is included. With default settings, weapons that add at least one block of entity reach can also be used. The threshold is configurable; setting it to zero restricts pushing to tagged items.
