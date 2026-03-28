# Architecture - Lava Obstacle Race (Obby)

## Overview

A 10-stage obstacle race where players navigate increasingly difficult hazards -- lava, moving platforms, crumbling paths, fireballs, spinning beams, rising lava, ice, and more. Players earn coins for completing stages and can spend them in a shop for power-ups. Classic obby genre with a volcanic theme.

## DataModel Structure

```
game
├── Workspace
│   ├── LavaFloor                  -- Global kill floor (Y=-10), Neon red, tagged "Lava"
│   └── Stages/
│       ├── Stage1/                -- "The Warm-Up": basic jump platforms
│       ├── Stage2/                -- "Lava River Crossing": narrow bridges
│       ├── Stage3/                -- "Moving Platforms": side-to-side platforms
│       ├── Stage4/                -- "Crumbling Path": fade-and-fall platforms
│       ├── Stage5/                -- "Fireball Alley": dodge fireballs in corridor
│       ├── Stage6/                -- "Spinning Beams": rotating beams over lava
│       ├── Stage7/                -- "Lava Rise": vertical climb, rising lava
│       ├── Stage8/                -- "Ice & Fire": slippery ice platforms + lava
│       ├── Stage9/                -- "The Gauntlet": all mechanics combined
│       └── Stage10/               -- "Final Sprint": closing lava walls + finish
│           └── FinishLine         -- Green neon part (Attribute: IsFinishLine)
│
├── ServerScriptService
│   ├── CheckpointManager          -- Tracks player checkpoints via Attributes
│   ├── LavaKill                   -- CollectionService "Lava" tag → kill on touch
│   ├── MovingPlatforms            -- TweenService on "MovingPlatform" tagged parts
│   ├── CrumblingParts             -- Fade + regenerate "Crumbling" tagged parts
│   ├── Fireballs                  -- Spawns projectiles from "FireballSpawner" parts
│   ├── SpinningBeams              -- Rotates "SpinningBeam" tagged parts via Heartbeat
│   ├── LavaRise                   -- Tweens "RisingLava" parts upward on loop
│   ├── IceParts                   -- Applies low-friction physics to "Ice" tagged parts
│   ├── CoinManager                -- Awards coins per stage, leaderstats, DataStore save
│   ├── ShopHandler                -- Validates purchases (StageSkip, SpeedBoost, ExtraLife)
│   └── FinishHandler              -- Detects finish line touch, fires FinishRace event
│
├── ReplicatedStorage
│   └── Events/
│       ├── BuyItem                -- Client → Server: shop purchase request
│       ├── UpdateCoins            -- Server → Client: sync coin count
│       ├── UpdateStage            -- Server → Client: stage change
│       ├── UpdateDeaths           -- Server → Client: death count
│       ├── StageCompleted         -- Server → Client: stage completion + reward
│       └── FinishRace             -- Server → Client: race complete with stats
│
├── StarterGui
│   └── ObbyHUD/                   -- ScreenGui (ResetOnSpawn = false)
│       ├── TimerFrame             -- Top center: elapsed time (MM:SS.s)
│       ├── StageFrame             -- Top left: "Stage X / 10"
│       ├── DeathFrame             -- Top right: death counter
│       ├── CoinFrame              -- Below deaths: coin counter
│       ├── StageNotification      -- Center popup on stage completion
│       ├── ShopButton             -- Bottom right: opens shop
│       ├── ShopFrame              -- Shop panel with 3 items
│       ├── FinishScreen           -- End screen: time, deaths, coins, play again
│       ├── HUDController          -- LocalScript: timer, stage/death/coin updates
│       ├── ShopController         -- LocalScript: shop toggle + buy logic
│       └── FinishController       -- LocalScript: finish screen + play again
│
├── Lighting
│   ├── Atmosphere                 -- Orange-red volcanic haze
│   ├── BloomEffect                -- Lava glow
│   ├── ColorCorrectionEffect      -- Warm volcanic tint
│   └── Sky                        -- Dark sky, stars
��
├── StarterPlayer                  -- Default avatar (no StarterCharacter)
├── ServerStorage                  -- (empty)
└── StarterPack                    -- (empty)
```

## Systems

### Tag-Based Mechanics (CollectionService)

All hazards and mechanics are driven by tags. Adding new stages requires zero new scripts -- just build parts and tag them.

| Tag | Behavior | Attributes |
|-----|----------|------------|
| `Lava` | Kills player on touch | -- |
| `Checkpoint` | Updates player.RespawnLocation | `Stage` (int) |
| `MovingPlatform` | Tweens between two positions | `StartPos`, `EndPos`, `Speed` |
| `Crumbling` | Shakes, fades, falls on touch; regenerates after 3s | -- |
| `FireballSpawner` | Emits deadly projectiles at interval | `Direction` (Vector3), `Interval`, `Speed` |
| `SpinningBeam` | Rotates around pivot via RunService.Heartbeat | `RotationSpeed`, `PivotX`, `PivotZ` |
| `RisingLava` | Tweens upward on loop, resets | `BottomY`, `TopY`, `RiseSpeed`, `ResetDelay` |
| `Ice` | Low friction (0.02) via CustomPhysicalProperties | -- |

### Checkpoint System
- Each stage has a SpawnLocation tagged "Checkpoint" with a `Stage` attribute
- `CheckpointManager` updates `player.RespawnLocation` on touch
- Only advances forward (stage N > current stage)
- Player attributes: `CurrentStage`, `Deaths`

### Economy
- **Coins**: Awarded on stage completion (10/25/50/100 by difficulty tier)
- **leaderstats**: IntValues for Coins and Stage (visible on player list)
- **DataStoreService**: Coins persist across sessions
- **Shop items**: Stage Skip (50), Speed Boost (30), Extra Life (20)

### Communication Pattern
```
Client (LocalScript)              Server (Script)
    │                                  │
    ├── BuyItem ──────────────────────>│  ShopHandler validates + applies
    │<──────────────────── UpdateCoins ─┤  CoinManager syncs balance
    │<────────────────── StageCompleted ┤  CoinManager on checkpoint reach
    │<──────────────────── FinishRace ──┤  FinishHandler on finish touch
```

## Stage Layout (Z-axis progression)

| Stage | Z Start | Z End | Key Mechanic |
|-------|---------|-------|-------------|
| 1 | 0 | 120 | Basic jumps |
| 2 | 120 | 215 | Narrow bridges |
| 3 | 215 | 320 | Moving platforms |
| 4 | 320 | 420 | Crumbling path |
| 5 | 420 | 520 | Fireballs |
| 6 | 520 | 615 | Spinning beams |
| 7 | 615 | 720 | Rising lava (vertical) |
| 8 | 720 | 828 | Ice & fire |
| 9 | 828 | 973 | Gauntlet (all combined) |
| 10 | 973 | 1100 | Final sprint + finish |
