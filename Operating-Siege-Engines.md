## Direct control

Right-click an available movable machine with an empty hand to take its operating position.

| Action | Control |
| --- | --- |
| Move forward or backward | `W` / `S` |
| Steer | `A` / `D` |
| Look around without changing aim | Hold **Free Look** (`Left Alt` by default) |
| Sight along a culverin or serpentine barrel | Hold **Sight along the barrel** (`V` by default) |
| Dismount | `Shift` |

Camera direction controls the aim on weapons that can traverse or elevate. Free Look temporarily separates the camera from the machine.

On the culverin and serpentine, barrel sighting moves the view over the breech so you can aim along the barrel while remaining at the gunner's position. Free Look and barrel sighting can each be set to toggle with a press instead of being held; see the client options in [Server Configuration](Server-Configuration#client-config). Keys can be rebound in Minecraft's controls.

## Towing

| Harnessed mount | Towed machines |
| --- | --- |
| <img src="images/mechanics/harnessed-horse.png" alt="Harnessed draft horse" width="250"> | <img src="images/mechanics/towing.png" alt="Draft mounts attached to siege engines" width="620"> |

Many wheeled machines can attach a compatible draft mount for towing.

1. Tame the mount and saddle it where the animal supports saddles.
2. Put it on a lead and bring it near the machine.
3. Right-click the machine with the lead to hitch it.
4. Right-click the machine again to mount the attached animal, then use the movement controls.

Right-click with a lead to detach the mount and return the lead to your hand. Shears detach it and drop the lead beside the machine. A machine can still be hitched if a movement setting is zero: a zero towing speed prevents travel, while a zero towing turn rate prevents steering.

By default, the machine and its draft mounts follow terrain height and collide with blocks while towing. Keep enough space for the frame and the harnessed animal, not just the wheels.

## Load limits

An overloaded machine loses durability until you remove enough weight. Repairs alone won’t stop the damage.

Count the machines resting on top and whatever they carry. For example, a culverin weighs **790 kg** on a tower, even though its own load limit is **250 kg**. The tower’s own weight doesn’t count against its limit.

Passengers count only if a data pack assigns their entity type a [mass](Data-Pack-Reference#engine-profiles). Siegeworks assigns no weight to players or recruits by default. Inventory contents add no weight.

| Machine | Default load limit |
| --- | ---: |
| Arcballista | 140 kg |
| Hwacha, Serpentine | 180 kg |
| Mantlet | 200 kg |
| Tower Crossbow | 220 kg |
| Culverin, Siege Ladder | 250 kg |
| Onager | 450 kg |
| Battering Ram | 600 kg |
| Mons Meg | 900 kg |
| Trebuchet | 1,100 kg |
| Siege Tower | 1,800 kg |

The [engine profile](Data-Pack-Reference#engine-profiles) sets the limit. The [server](Server-Configuration#global-rules) sets the damage rate.

## Loading

Artillery is loaded one stage at a time. Right-click with the item requested by the action bar and remain within nine blocks until the progress completes. Keep the required item in the same hand.

- Consumable ammunition and powder are removed when their stage completes.
- Rammers and flint and steel lose durability instead of being consumed.
- Only one person can perform a loading stage at a time.
- Completed stages are retained if a later stage is interrupted.
- The operator can continue loading supported artillery while mounted.

## Tension

The tower crossbow, arcballista, onager and trebuchet wind automatically after ammunition is loaded. When winding is complete, sneak-right-click the machine with an empty hand to cycle its tension from 20% to 110%. Tension multiplies launch speed, changing range and kinetic energy.

## Damage and teams

By default, siege engines accept damage from axes, vindicators, explosions and direct hits from Siegeworks bolts and rockets. Friendly-fire rules also apply to projectiles and to machines owned by teammates. Who may use a machine is described in [Ownership and Capture](Ownership-and-Capture).

Server owners can change accepted damage sources and projectile behavior through data packs; see [Data Pack Reference](Data-Pack-Reference).
