<p align="center">
  <img src="images/engines/siege-tower.png" alt="Siege Tower" width="460">
</p>

The siege tower has three internal floors, fixed ladders, 35 Villager Recruits seats and a controllable drawbridge. Players can walk through its model and climb the internal structure directly.

## Movement and bridge

One driver and five additional pushers form the external movement crew. The default server configuration requires at least two active crew members and reaches full speed with all six. A team of draft mounts can replace the pushers while towing.

The driver boards from the rear operating position; further players can occupy free pushing positions. On the third floor, empty-hand right-click toggles the drawbridge. Sneak-right-click cycles its five landing-angle presets. The descending bridge stops at a valid landing surface.

<p align="center">
  <img src="images/states/siege-tower-bridge-lowered.png" alt="Siege Tower with its bridge lowered" width="520">
</p>

## Coverings and banners

Right-click with tagged leather materials to build the lower and then upper covering. Each layer requires 64 items and adds 50 maximum durability. Any completed covering also makes the tower fireproof.

<p align="center">
  <img src="images/states/siege-tower-covered.png" alt="Siege Tower with leather coverings" width="430">
</p>

Up to four banners can be installed by right-clicking the tower with a banner. Shears remove the most recently installed banner; sneak-right-click with shears removes the upper leather layer before the lower one and returns the materials used.

Coverings and banners use the machine's normal [access rules](Ownership-and-Capture#who-may-use-an-engine), including allied Recruits factions. Creative players can also customize it.

## Recruits

The interior has 13 seats on the first floor, 13 on the second and 9 on the third. These seats, automated bridge crossing and group unloading are used by the Villager Recruits integration; see [Integrations](Integrations).

Unload and return orders apply to the selected groups. Returning recruits enter over the open bridge, not by touching the tower's frame. The bridge waits to raise automatically until recruits have cleared it; a manual close or movement of the tower cancels an active return crossing.

| Property | Value |
| --- | ---: |
| Base durability | 350 |
| Maximum durability with two coverings | 450 |
| Movement crew | 1 driver and 5 pushers |
| Interior recruit capacity | 35 |
| Drawbridge presets | 60° / 75° / 90° / 105° / 120° |
| Data ID | `siege_tower` |
