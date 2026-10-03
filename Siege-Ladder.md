Siege ladders provide a physical route over walls for players and compatible NPCs. Four blueprints are available, producing ladders with one to four added sections.

| 4 sections | 3 sections | 2 sections |
| --- | --- | --- |
| <img src="images/states/siege-ladder-4-sections.png" alt="Four-section siege ladder" height="420"> | <img src="images/states/siege-ladder-3-sections.png" alt="Three-section siege ladder" height="330"> | <img src="images/states/siege-ladder-2-sections.png" alt="Two-section siege ladder" height="230"> |

## Deployment

After construction or placement, the ladder waits briefly and then tips forward until it reaches a surface or its maximum lean. Walk onto the rungs to climb; the collision and climbing path follow the ladder's actual angle.

<p align="center">
  <img src="images/states/siege-ladder-leaning.png" alt="Deployed siege ladder" height="420">
</p>

Sneak-right-click an unused ladder with an empty hand to pick it up. The item keeps its section count, durability, custom name and ownership. A ladder cannot be collected while someone is using it or during dismantling. The owner's team and allied Recruits factions may relocate it; enemies may not.

| Property | Value |
| --- | ---: |
| Durability | 90 |
| Added sections | 1–4 |
| Nominal length | 6 / 9 / 12 / 15 blocks |
| Deployment delay | 35 ticks |
| Maximum lean | 89° |
| Movement | Tips into position; otherwise stationary |
| Data ID | `siege_ladder` |
