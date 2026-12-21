Server settings are split into two files. On Forge 1.20.1 they are stored in the world:

```text
world/serverconfig/siegeworks-server.toml
world/serverconfig/siegeworks-engines.toml
```

`siegeworks-server.toml` contains shared rules: block destruction, ownership, capture, deployment limits, weathering, ladder pushing, performance and integrations. `siegeworks-engines.toml` contains each machine's movement, loading and crew settings. Both are server configs and are synchronized to connected clients.

Recent NeoForge 1.21.1 builds create server configs in `config/` by default; existing files in `world/serverconfig/` override those defaults for that world. Migration writes the engine file beside the old server file, preserving its scope. To use world-specific overrides, keep both files together in that world's `serverconfig/` directory.

Machine speeds are in **blocks per second**, turn rates in **degrees per second**, and machine durations in **seconds**. Fractional seconds are supported and loading/recovery durations round to the nearest game tick (0.05 seconds). Shared rules use the units stated in their comments: for example, the incendiary fuse still uses ticks. Minecraft normally runs at 20 ticks per second.

Both server configs use `configVersion = 1`. This is the config layout version, not the mod version; leave it unchanged. The loader adds missing settings and keeps valid existing values. Updating does not require deleting the configs, and changed defaults do not overwrite your settings. Edit server files while the server/world is stopped, then start it again. Modpacks can supply templates in `defaultconfigs/`, used when the loader first creates a config file; existing files keep their values.

Fabric uses Forge Config API Port to load and synchronize the same server configs. When locating an existing configuration, check the world's `serverconfig/` directory and the game's `config/` directory before creating another copy.

On the first load after updating to beta.10, the old `[engines]` table is automatically moved from `siegeworks-server.toml` to `siegeworks-engines.toml`. Speeds, turn rates, acceleration/braking and durations are converted to the new units, and `mangonel` becomes `onager`, including its deployment limit. Explicit values already present in the new file take priority. The original files are kept beside the configs with the suffix `.pre-engines.bak`; a failed migration stops loading rather than discarding the old settings.

Damage, ammunition, engine health, projectile mass, material properties and construction materials/hammer strikes use [datapack profiles](Data-Pack-Reference). They are not duplicated in the engine config.

## Engine movement

In `siegeworks-engines.toml`, every engine has a `[<id>.movement]` section, for example `[culverin.movement]`.

| Key | Meaning |
| --- | --- |
| `playerSpeed` | Maximum forward speed under direct control, in blocks per second. |
| `horseSpeed` | Maximum forward speed while towed, in blocks per second. Draft-team bonuses still apply. |
| `playerAccelerationSeconds` / `horseAccelerationSeconds` | Time from rest to the corresponding maximum speed. `0` means instant; `-1` disables acceleration. |
| `playerDecelerationSeconds` / `horseDecelerationSeconds` | Time to stop from the corresponding maximum speed after input stops. `0` means instant; `-1` disables this braking contribution. Ordinary rolling braking can still apply. |
| `reverseSpeedMultiplier` | Reverse maximum as a fraction of forward speed. |
| `playerTurnDegreesPerSecond` / `horseTurnDegreesPerSecond` | Steering rate for direct and towed movement, in degrees per second. |

A speed of zero disables forward/reverse movement in that mode. A turn rate of zero disables steering in that mode.

| Engine ID | Player speed (blocks/s) | Towed speed (blocks/s) | Recovery (seconds) |
| --- | ---: | ---: | ---: |
| `culverin` | 1.3 | 4.6 | 3.75 |
| `serpentine` | 0.9 | 3.8 | 5.25 |
| `mons_meg` | 0.36 | 2.2 | 30 |
| `tower_crossbow` | 0 | 0 | 4.75 |
| `arcballista` | 1.5 | 4.2 | 2.4 |
| `onager` | 1.1 | 3.4 | 0.5 |
| `trebuchet` | 0 | 0 | 3 |
| `battering_ram` | 0.6 | 1.8 | 4 |
| `mantlet` | 1.7 | 4.2 | 0 |
| `siege_tower` | 0.44 | 2.4 | 0 |
| `siege_ladder` | 0 | 0 | 0 |
| `hwacha` | 1.1 | 3.8 | 5 |

Recovery is `recoverySeconds` under `[<id>.operation]` and blocks another loading or activation cycle until it ends. Some machines have a minimum recovery to preserve the firing/impact moment in their animation.

For example:

```toml
[culverin.movement]
playerSpeed = 1.3
playerAccelerationSeconds = 0.8
playerDecelerationSeconds = 0.8
playerTurnDegreesPerSecond = 20.0
```

This gives a culverin a direct-control maximum of 1.3 blocks/second, reached from rest in 0.8 seconds, with a matching 0.8-second stop. Turning is scaled by travel speed. Crew, towing and terrain can affect actual movement. Changing maximum speed while keeping the same acceleration time also changes acceleration.

## Loading durations

Timed loading stages are under `[<id>.operation.loading]`. Only stages used by that machine are present: `powderSeconds` adds powder, `ramChargeSeconds` rams the charge, `ammunitionSeconds` inserts ammunition, `ramProjectileSeconds` rams the projectile, `primingSeconds` primes the weapon, `boltSeconds` places a bolt, `stoneSeconds` loads stones, `fireProjectileSeconds` loads an incendiary projectile, `rocketSeconds` inserts one rocket, and `windingSeconds` winds to full tension.

Changing a winding duration also changes the speed of the corresponding reload animation.

## Siege tower crew

`[siege_tower.crew]` in `siegeworks-engines.toml` contains:

| Key | Default | Meaning |
| --- | ---: | --- |
| `minimumCrew` | 2 | Active driver/pushers required before the tower can move. |
| `fullSpeedCrew` | 6 | Crew size that reaches configured movement speed. |
| `minimumCrewSpeedMultiplier` | 0.30 | Speed fraction available at minimum crew. |

## Global rules

- `[rules.enabledEngines]` controls new deployments. Set `trebuchet = false` here to prevent new trebuchets. Existing machines stay in the world. To disable a plan itself, use [Axiomata's blueprint blacklist](https://github.com/mess1re/axiomata/wiki/Commands-and-Configuration#disabling-blueprints).
- `[rules]` → `overloadDamageRate` sets the fraction of maximum health lost per second at twice the [load limit](Operating-Siege-Engines#load-limits). The default `0.10` costs 10% per second at twice capacity and 5% at 1.5 times capacity. Set it to `0` to disable overload damage.
- `[rules.deploymentLimits]` sets a per-scoreboard-team limit for each engine. `0` means unlimited; players without a team are counted separately.
- `[rules.ownership]` controls who may use and capture engines; see below.
- `[rules.terrain]` controls block damage and fracture energy; see below.
- `[rules.incendiary].fuseTicks` is how long a lit incendiary pot burns before it bursts, wherever it is: placed, loaded or in flight. It defaults to `200` (10 seconds). What goes into a pot and what it does are a datapack profile; see [Incendiary pots](Data-Pack-Reference#incendiary-pots).
- `[rules.weathering]` controls how engines weather; see below.
- `[rules.ladderPushing]` controls pushing a ladder off a wall; see below.
- `[movement].geometryTerrainCollision` selects model-geometry terrain collision for moving machines. It defaults to `true`.
- `[performance.blockDebris]` controls physical flying debris without changing projectile damage or block destruction. The shared default limit is 32 debris entities per world tick.
- `[integrations.recruits].maxFireZoneRadius` limits map-selected artillery zones and defaults to 64 blocks.

## Terrain damage

Section: `[rules.terrain]`

| Key | Default | Meaning |
| --- | --- | --- |
| `blockDamage` | `RESPECT_PROTECTION` | Checks whether the responsible player may break the block. `EVERYWHERE` skips the player check, but integrations can still veto damage. `NEVER` protects blocks while creatures and machines still take damage. |
| `stoneFractureEnergy` | 50000.0 | Energy in J/m³ needed to fracture solid stone. Higher values make blocks harder to destroy; lower values make them easier. |

`blockDamage` applies to projectiles and rams; fire placement and flying debris also respect it. With `RESPECT_PROTECTION`, claim mods and spawn protection decide whether the responsible player may break the affected block. An offline owner is checked using their own profile. If the hit has no responsible player, it needs an explicit grant from a [protection integration](Integrations#server-api).

The default fracture energy is a gameplay value so repeated artillery fire can breach thick walls. Other materials scale from stone. This setting changes craters and accumulated cracks, not projectile flight, penetration resistance or entity damage. A datapack's `fractureEnergy` overrides it for matching blocks; see [Block materials](Data-Pack-Reference#block-materials).

### Hide cracks without stopping destruction

In Axiomata, set `showBlockDamage = false` under `[blockDamage]`. Use `config/axiomata-client.toml` for your own view or `axiomata-ballistics-server.toml` in the server config directory for everyone. Damage still accumulates and blocks still break. Mining cracks are unaffected.

## Weathering

Section: `[rules.weathering]`. See [Weathering and wax](Construction-and-Maintenance#weathering-and-wax).

| Key | Default | Meaning |
| --- | ---: | --- |
| `enabled` | true | Whether engines weather. |
| `daysUnderOpenSky` | 20.0 | In-game days under the open sky before an engine weathers. Time under a roof does not count. |
| `rainMultiplier` | 2.0 | How much faster an engine weathers while it rains on it. |
| `healthLoss` | 0.35 | Share of its maximum health an engine loses when it weathers, never dropping below 1. A repair restoring at least this share makes it fresh again. |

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
| `abandonAfterDays` | 14 | Real-world days without the owner or their team online before an engine loses its owner. `0` keeps ownership forever. |

## Ladder pushing

Section: `[rules.ladderPushing]` in `siegeworks-server.toml`.

| Key | Default | Meaning |
| --- | ---: | --- |
| `baseSeconds` | 1.5 | Time to push an empty, upright ladder off the wall. |
| `perClimber` | 0.5 | Added fraction of base time per climber: three climbers make the time 2.5 times as long. |
| `per45Degrees` | 1.0 | Added fraction of base time per 45 degrees of lean from vertical. |
| `minReachBonus` | 1.0 | Extra weapon reach, in blocks over a bare hand, needed to push ladders. Tagged items always work; `0` permits only the tag. |
| `liftBlocks` | 1.0 | Distance the ladder's top eases away from the wall while bracing. Releasing early lets it fall back. |

## Collision, debris and integration limits

These settings remain in `siegeworks-server.toml`.

| Section | Key | Default | Meaning |
| --- | --- | ---: | --- |
| `[movement]` | `geometryTerrainCollision` | true | Check a moving machine's model geometry against terrain. `false` restores bounding-box movement. |
| `[performance.blockDebris]` | `enableFlyingBlockDebris` | true | Create physical flying block debris when impacts destroy blocks. |
| `[performance.blockDebris]` | `maxFlyingBlockDebrisPerTick` | 32 | Shared world-wide debris creation limit per tick. `0` disables it. |
| `[integrations.recruits]` | `maxFireZoneRadius` | 64 | Maximum radius, in blocks, of an artillery zone selected on the Recruits map. |

Debris settings change the debris entities, while block destruction and combat calculations continue to use their own settings.

## Client config

File: `config/siegeworks-client.toml`

| Section | Key | Default | Meaning |
| --- | --- | --- | --- |
| `[effects]` | `hwachaLights` | true | Light up the launcher and flying singijeons with a [dynamic lighting mod](Integrations#dynamic-lighting). Switching this off leaves the visible flames. |
| `[recruitsMap]` | `showTroops` | true | Show owned recruit-group markers on the Recruits world map. |
| `[updates]` | `showNotice` | true | Show a clickable update message in chat once per game launch. |
| `[aiming]` | `freeLookToggles` | false | Toggle free look with a press instead of holding the key. |
| `[aiming]` | `barrelSightToggles` | false | Toggle the cannon barrel sight with a press instead of holding the key. |

Update notices do not download or install jars. On Fabric, `showNotice = false` also stops the network check. On Forge and NeoForge, it only hides the chat message. The loader controls version checks and the Mods screen indicator.
