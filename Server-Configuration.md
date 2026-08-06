# Server Configuration

The per-world config is:

```text
world/serverconfig/siegeworks-server.toml
```

All durations are ticks. Minecraft runs at 20 ticks per second.

## Per-engine movement

Each engine has an `[engines.<id>.movement]` section.

| Key | Meaning | Range |
| --- | --- | --- |
| `playerSpeed` | Maximum forward speed under player control | 0 to 10 |
| `horseSpeed` | Maximum forward speed while horse-drawn | 0 to 10 |
| `playerAcceleration` | Speed gained per tick under player control | 0 to 10 |
| `horseAcceleration` | Speed gained per tick while horse-drawn | 0 to 10 |
| `deceleration` | Speed lost per tick after throttle is released | 0 to 10 |
| `reverseSpeedMultiplier` | Reverse maximum as a fraction of forward speed | 0 to 1 |
| `playerTurnDegreesPerTick` | Player-driven steering rate | 0 to 180 |
| `horseTurnDegreesPerTick` | Horse-drawn steering rate | 0 to 180 |

Speed and turn values are independent for every engine. A value of zero makes that mode stationary.

## Default movement and recovery values

`recoveryTicks` is stored under `[engines.<id>.operation]`. It controls the delay after firing or activation before loading can start again. Ribauldequin, mangonel, trebuchet and battering ram enforce a small minimum so their fixed animation event can occur.

| Engine ID | Player speed | Horse speed | Player turn | Horse turn | Recovery |
| --- | ---: | ---: | ---: | ---: | ---: |
| `cannon` | 0.06 | 0.28 | 0.95 | 0.57 | 90 |
| `mons_meg` | 0.025 | 0.18 | 0.27 | 0.17 | 600 |
| `ribauldequin` | 0.05 | 0.24 | 0.60 | 0.38 | 90 |
| `ballista` | 0 | 0 | 0 | 0 | 95 |
| `arcballista` | 0.08 | 0.22 | 1.40 | 0.85 | 48 |
| `mangonel` | 0.07 | 0.28 | 0.48 | 0.31 | 10 |
| `trebuchet` | 0 | 0 | 0 | 0 | 60 |
| `battering_ram` | 0.03 | 0.22 | 0.32 | 0.20 | 50 |
| `mantlet` | 0.075 | 0.28 | 0.70 | 0.47 | 0 |
| `siege_tower` | 0.018 | 0.12 | 0.15 | 0.11 | 0 |
| `siege_ladder` | 0 | 0 | 0 | 0 | 0 |
| `hwacha` | 0.055 | 0 | 0.72 | 0 | 100 |

Turn values are degrees per tick. Reverse speed defaults to `0.55` for every engine.

## Loading-stage keys

Stage settings are under `[engines.<id>.operation.loading]`.

| Engine | Keys and defaults |
| --- | --- |
| Cannon | `powderTicks=105`, `ramChargeTicks=75`, `ammunitionTicks=75`, `ramProjectileTicks=65`, `primingTicks=30` |
| Mons Meg | `powderTicks=190`, `ramChargeTicks=145`, `ammunitionTicks=160`, `ramProjectileTicks=130`, `primingTicks=50` |
| Ribauldequin | `powderTicks=150`, `ramChargeTicks=120`, `ammunitionTicks=120`, `ramProjectileTicks=105`, `primingTicks=35` |
| Ballista | `boltTicks=115`, `windingTicks=100` |
| Arcballista | `boltTicks=72`, `windingTicks=60` |
| Mangonel | `stoneTicks=95`, `fireProjectileTicks=105`, `windingTicks=170` |
| Trebuchet | `stoneTicks=150`, `fireProjectileTicks=165`, `rottenFleshTicks=180`, `windingTicks=320` |
| Hwacha | `rocketTicks=10` per inserted singijeon, `primingTicks=24` |

Stage durations control manual interaction time. Winding durations also scale the matching reload animation.

## Siege tower crew

Tower crew settings are under `[engines.siege_tower.crew]`.

| Key | Meaning | Default |
| --- | --- | ---: |
| `minimumCrew` | Active crew required before the tower can move; the driver counts | 2 |
| `fullSpeedCrew` | Active crew required to reach configured player speed | 7 |
| `minimumCrewSpeedMultiplier` | Speed multiplier at the minimum crew size | 0.30 |

The tower has one driver and six rear pushing positions. Movement and steering scale linearly from `minimumCrewSpeedMultiplier` to full speed as active crew increases from `minimumCrew` to `fullSpeedCrew`.

## Deployment limits

Per-team limits are stored under `[rules.deploymentLimits]`. Every engine ID, including `hwacha`, defaults to `0`, which means unlimited. Players without a scoreboard team are counted individually.

## Physical block debris

Impact and explosion debris settings are under `[performance.blockDebris]`.

| Key | Meaning | Default | Range |
| --- | --- | ---: | ---: |
| `enableFlyingBlockDebris` | Create flying block entities when impacts or explosions destroy blocks | `true` | `true` / `false` |
| `maxFlyingBlockDebrisPerTick` | Maximum flying block entities created per world tick across simultaneous impacts | `32` | 0 to 512 |

Set `enableFlyingBlockDebris=false` or `maxFlyingBlockDebrisPerTick=0` to disable physical debris. This does not change projectile trajectories, penetration, damage or block destruction.

## Villager Recruits integration

`[integrations.recruits].maxFireZoneRadius` limits artillery zones drawn on the Recruits world map. The default is `64`; the valid range is 1 to 256 blocks.

The client-side map marker setting is stored in `config/siegeworks-client.toml` as `[recruitsMap].showTroops`. It can also be toggled in the Recruits map settings panel.
