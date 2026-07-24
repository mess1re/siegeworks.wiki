# Server Configuration

The per-world config is:

```text
world/serverconfig/siegeworks-server.toml
```

All durations are ticks. Minecraft runs at 20 ticks per second.

## Per-engine keys

Each engine has an `[engines.<id>]` section.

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
| `cooldownTicks` | Recovery/cooling time after firing or activation | engine-specific minimum to 72000 |

Speed and turn values are independent for every engine. A value of zero makes that mode stationary. Cooldowns do not change animation playback speed. Ribauldequin, mangonel, trebuchet and battering ram enforce a small minimum cooldown so their fixed firing or impact event still occurs.

## Default movement and cooldown values

| Engine ID | Player speed | Horse speed | Player turn | Horse turn | Cooldown |
| --- | ---: | ---: | ---: | ---: | ---: |
| `cannon` | 0.06 | 0.28 | 0.95 | 0.57 | 120 |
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

Turn values are degrees per tick. Reverse speed defaults to `0.55` for every engine.

## Loading-stage keys

Stage settings are under `[engines.<id>.loadingStages]`.

| Engine | Keys and defaults |
| --- | --- |
| Cannon | `powderTicks=120`, `ramChargeTicks=85`, `ammunitionTicks=80`, `ramProjectileTicks=75`, `primingTicks=35` |
| Mons Meg | `powderTicks=190`, `ramChargeTicks=145`, `ammunitionTicks=160`, `ramProjectileTicks=130`, `primingTicks=50` |
| Ribauldequin | `powderTicks=190`, `ramChargeTicks=150`, `ammunitionTicks=150`, `ramProjectileTicks=130`, `primingTicks=45` |
| Ballista | `boltTicks=115` |
| Arcballista | `boltTicks=72` |
| Mangonel | `stoneTicks=95`, `fireProjectileTicks=105` |
| Trebuchet | `stoneTicks=150`, `fireProjectileTicks=165`, `rottenFleshTicks=180` |

Stage durations control manual interaction time. They do not accelerate or slow animation playback.

## Siege tower crew

Tower crew settings are under `[engines.siege_tower.crew]`.

| Key | Meaning | Default |
| --- | --- | ---: |
| `minimumCrew` | Active crew required before the tower can move; the driver counts | 2 |
| `fullSpeedCrew` | Active crew required to reach configured player speed | 7 |
| `minimumCrewSpeedMultiplier` | Speed multiplier at the minimum crew size | 0.30 |

The tower has one driver and six rear pushing positions. Movement and steering scale linearly from `minimumCrewSpeedMultiplier` to full speed as active crew increases from `minimumCrew` to `fullSpeedCrew`.

## Physical block debris

Impact and explosion debris settings are under `[blockDebris]`.

| Key | Meaning | Default | Range |
| --- | --- | ---: | ---: |
| `enableFlyingBlockDebris` | Create flying block entities when impacts or explosions destroy blocks | `true` | `true` / `false` |
| `maxFlyingBlockDebrisPerTick` | Maximum flying block entities created per world tick across simultaneous impacts | `32` | 0 to 512 |

Set `enableFlyingBlockDebris=false` or `maxFlyingBlockDebrisPerTick=0` to disable physical debris. This does not change projectile trajectories, penetration, damage or block destruction.
