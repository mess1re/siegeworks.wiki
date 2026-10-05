Siege ladders provide a physical route over walls for players and compatible NPCs. A ladder is crafted as a base and built up section by section with the construction hammer; it can then be carried by hand to where it is needed.

| 4 sections | 3 sections | 2 sections |
| --- | --- | --- |
| <img src="images/states/siege-ladder-4-sections.png" alt="Four-section siege ladder" height="420"> | <img src="images/states/siege-ladder-3-sections.png" alt="Three-section siege ladder" height="330"> | <img src="images/states/siege-ladder-2-sections.png" alt="Two-section siege ladder" height="230"> |

## Building

1. Craft a **Siege Ladder** base from six logs of any type and three sticks; see [Items and Recipes](Items-and-Recipes#recipes).
2. Hold the base in your off hand and a construction hammer in your main hand, use either item, choose a spot and start construction. The base already stands.
3. Each section takes four logs of any type, three sticks and twelve hammer blows.
4. Sneak-attack the ladder with the hammer to finish it at any point after the base, or keep going up to four sections.

Right-clicking the ground with a ladder item places it as it is, without construction: a crafted base becomes a ladder with no sections. A ladder started from a base needs no drawn blueprint and is built at its exact cost, without drawing quality. A ladder item that already has sections continues from where it stopped when held with the hammer. While it is being built, the ladder stays upright where it was placed; only its finished parts can be touched.

## Deployment

After construction or placement, the ladder waits briefly and then tips forward until it reaches a surface or its maximum lean. Walk onto the rungs to climb; the collision and climbing path follow the ladder's actual angle.

<p align="center">
  <img src="images/states/siege-ladder-leaning.png" alt="Deployed siege ladder" height="420">
</p>

## Carrying

Sneak-right-click a finished ladder at its foot with an empty hand to take it up. A ladder of up to two sections is carried level over your head; a longer one is held two thirds up with its foot dragging behind. Sneak-right-click again to set it down upright in front of you; it then tips onto whatever is ahead.

While carrying, both hands are busy: you cannot use items, attack or sprint, and every part of the ladder slows you a little. Damage does not make you drop it. If you die, it falls from where it was; if you log out, it leaves with you and is back in your hands when you return.

A ladder cannot be taken up while someone is on it or during dismantling. The owner's team and allied Recruits factions may move it; enemies may not. Recruits relocate ladders as items, keeping their sections, durability and name.

| Property | Value |
| --- | ---: |
| Durability | 90 |
| Sections | 0–4 |
| Nominal length | 3 / 6 / 9 / 12 / 15 blocks |
| Deployment delay | 35 ticks |
| Maximum lean | 89° |
| Movement | Tips into position; otherwise carried by hand |
| Data ID | `siege_ladder` |
