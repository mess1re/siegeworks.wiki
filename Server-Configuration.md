The per-world server configuration is stored at:

```text
world/serverconfig/siegeworks-server.toml
```

Durations are measured in ticks; Minecraft runs at 20 ticks per second.

Both server and client configs use `configVersion = 1`. This is the config layout version, not the mod version; leave it unchanged. The loader adds missing settings and keeps valid existing values. Updating does not require deleting the configs, and changed defaults do not overwrite your settings.

## Engine movement

Every engine has an `[engines.<id>.movement]` section.

| Key | Meaning |
| --- | --- |
| `playerSpeed` | Maximum forward speed under direct control, in blocks per tick. |
| `horseSpeed` | Maximum forward speed while towed, in blocks per tick. |
| `playerAcceleration` / `horseAcceleration` | Speed gained per tick. |
| `playerDeceleration` / `horseDeceleration` | Speed lost per tick after input stops. |
| `reverseSpeedMultiplier` | Reverse maximum as a fraction of forward speed. |
| `playerTurnDegreesPerTick` / `horseTurnDegreesPerTick` | Steering rate for direct and towed movement. |

A speed or matching turn value of zero makes that movement mode stationary.

| Engine ID | Player speed | Towed speed | Recovery ticks |
| --- | ---: | ---: | ---: |
| `culverin` | 0.065 | 0.23 | 75 |
| `serpentine` | 0.045 | 0.19 | 105 |
| `mons_meg` | 0.018 | 0.11 | 600 |
| `tower_crossbow` | 0 | 0 | 95 |
| `arcballista` | 0.075 | 0.21 | 48 |
| `mangonel` | 0.055 | 0.17 | 10 |
| `trebuchet` | 0 | 0 | 60 |
| `battering_ram` | 0.03 | 0.09 | 80 |
| `mantlet` | 0.085 | 0.21 | 0 |
| `siege_tower` | 0.022 | 0.12 | 0 |
| `siege_ladder` | 0 | 0 | 0 |
| `hwacha` | 0.055 | 0.19 | 100 |

Recovery is configured under `[engines.<id>.operation]` and blocks another loading or activation cycle until it ends.

## Loading durations

Timed loading stages are under `[engines.<id>.operation.loading]`. Only stages used by that machine are present, for example `powderTicks`, `ramChargeTicks`, `ammunitionTicks`, `ramProjectileTicks`, `primingTicks`, `boltTicks`, `stoneTicks`, `fireProjectileTicks`, `rocketTicks` and `windingTicks`.

Changing a winding duration also changes the speed of the corresponding reload animation.

## Siege tower crew

`[engines.siege_tower.crew]` contains:

| Key | Default | Meaning |
| --- | ---: | --- |
| `minimumCrew` | 2 | Active driver/pushers required before the tower can move. |
| `fullSpeedCrew` | 6 | Crew size that reaches configured movement speed. |
| `minimumCrewSpeedMultiplier` | 0.30 | Speed fraction available at minimum crew. |

## Global rules

- `[rules.deploymentLimits]` sets a per-scoreboard-team limit for each engine. `0` means unlimited; players without a team are counted separately.
- `[rules.ownership]` controls who may use and capture engines; see below.
- `[rules.terrain]` controls block damage and fracture energy; see below.
- `[rules.incendiary].fuseTicks` is how long a lit incendiary pot burns before it bursts, wherever it is: placed, loaded or in flight. It defaults to `140` (7 seconds). What goes into a pot and what it does are a datapack profile; see [Incendiary pots](Data-Pack-Reference#incendiary-pots).
- `[movement].geometryTerrainCollision` selects model-geometry terrain collision for moving machines. It defaults to `true`.
- `[performance.blockDebris]` controls physical flying debris without changing projectile damage or block destruction. The shared default limit is 32 debris entities per world tick.
- `[integrations.recruits].maxFireZoneRadius` limits map-selected artillery zones and defaults to 64 blocks.

## Terrain damage

Section: `[rules.terrain]`

| Key | Default | Meaning |
| --- | --- | --- |
| `blockDamage` | `EVERYWHERE` | `EVERYWHERE` allows siege damage anywhere. `RESPECT_PROTECTION` allows it only where the player responsible for the machine may break blocks. `NEVER` disables siege block damage, without disabling damage to creatures or machines. |
| `stoneFractureEnergy` | 50000.0 | Energy in J/m³ needed to fracture solid stone. Higher values make blocks harder to destroy; lower values make them easier. |

`blockDamage` applies to projectiles and rams; fire placement and flying debris also respect it. With `RESPECT_PROTECTION`, claim mods and spawn protection decide whether the responsible player may break the affected block. An offline owner is checked using their own profile.

The default fracture energy is a gameplay value so repeated artillery fire can breach thick walls. Other materials scale from stone. This setting changes craters and accumulated cracks, not projectile flight, penetration resistance or entity damage. A datapack's `fractureEnergy` overrides it for matching blocks; see [Block materials](Data-Pack-Reference#block-materials).

## Ownership and capture

See [Ownership and Capture](Ownership-and-Capture) for how these rules play out.

| Key | Default | Description |
| --- | --- | --- |
| `enforceOwnership` | true | Limit an owned engine to its owner, their team and allied factions. `false` lets anyone use any engine. |
| `teammatesMayDismantle` | true | Let the owner's team and allies dismantle the engine, not only the owner. |
| `allowCapture` | true | Let enemies capture engines left without their crew. |
| `captureRequiresDefenderOnline` | true | Allow capture only while the owner or a member of their team is online. |
| `captureSecondsPerDismantleHit` | 0.5 | Capture time per hammer strike needed to dismantle the engine. |
| `minimumCaptureSeconds` | 8 | Shortest capture time. |
| `maximumCaptureSeconds` | 45 | Longest capture time. |
| `abandonAfterDays` | 14 | Days without the owner or their team online before an engine loses its owner. `0` keeps ownership forever. |

## Client config

File: `config/siegeworks-client.toml`

| Section | Key | Default | Meaning |
| --- | --- | --- | --- |
| `[recruitsMap]` | `showTroops` | true | Show owned recruit-group markers on the Recruits world map. |
| `[updates]` | `showNotice` | true | Show a clickable update message in chat once per game launch. |

Update notices do not download or install jars. The loader's global version-check setting controls the network check and Mods-screen indicator; `showNotice` only controls the chat message.
