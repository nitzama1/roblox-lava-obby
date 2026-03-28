# Progress - Lava Obstacle Race (Obby)

## Completed

### Core Systems
- [x] Global lava kill floor
- [x] CheckpointManager (server script, attribute-based)
- [x] LavaKill (CollectionService "Lava" tag)
- [x] Volcanic lighting & atmosphere (dark sky, bloom, color correction)

### Stages
- [x] Stage 1: The Warm-Up (basic jump platforms)
- [x] Stage 2: Lava River Crossing (narrow bridges)
- [x] Stage 3: Moving Platforms (side-to-side over lava)
- [x] Stage 4: Crumbling Path (fade + regenerate)
- [x] Stage 5: Fireball Alley (corridor with fireball spawners)
- [x] Stage 6: Spinning Beams (rotating beams over lava)
- [x] Stage 7: Lava Rise (vertical climb, rising lava)
- [x] Stage 8: Ice & Fire (slippery ice + lava gaps)
- [x] Stage 9: The Gauntlet (all mechanics combined)
- [x] Stage 10: Final Sprint (closing lava walls + finish line)

### Mechanic Scripts
- [x] MovingPlatforms (TweenService)
- [x] CrumblingParts (shake + fade + regenerate)
- [x] Fireballs (spawner + projectile + auto-destroy)
- [x] SpinningBeams (RunService.Heartbeat rotation)
- [x] LavaRise (tween up + reset loop)
- [x] IceParts (low-friction CustomPhysicalProperties)

### Economy & Shop
- [x] CoinManager (awards coins per stage, leaderstats, DataStore)
- [x] ShopHandler (StageSkip, SpeedBoost, ExtraLife)
- [x] RemoteEvents in ReplicatedStorage/Events

### UI
- [x] ObbyHUD ScreenGui
- [x] Timer display (top center)
- [x] Stage indicator (top left)
- [x] Death counter (top right)
- [x] Coin display (below deaths)
- [x] Stage completion notification popup
- [x] Shop button + shop panel with 3 items
- [x] Finish screen (time, deaths, coins, play again)
- [x] HUDController LocalScript
- [x] ShopController LocalScript
- [x] FinishController LocalScript
- [x] FinishHandler server script

### Documentation
- [x] architecture.md
- [x] progress.md
- [x] decisions.md

## Planned / Not Started

- [ ] Sound effects (lava bubbling, fireball whoosh, checkpoint ding, finish fanfare)
- [ ] Background music
- [ ] Leaderboard (global fastest times)
- [ ] More stages (expandable via tag system)
- [ ] Mobile optimization / touch controls testing
- [ ] Anti-exploit measures (server-side validation of movement)
