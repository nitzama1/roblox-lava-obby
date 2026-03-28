# Decisions - Lava Obstacle Race (Obby)

This file records architectural and design decisions made during development.

---

## DEC-001: Tag-based mechanic system (CollectionService)

**Status**: Accepted
**Date**: 2026-03-27

**Context**: The game has 10 stages with 7+ different hazard types. Each mechanic needs to work across multiple stages.

**Decision**: Use CollectionService tags for all mechanics (Lava, MovingPlatform, Crumbling, FireballSpawner, SpinningBeam, RisingLava, Ice, Checkpoint). Each script listens for its tag and handles all instances automatically.

**Consequences**:
- Adding new stages requires zero new scripts -- just build parts and apply tags
- Attributes on parts store per-instance config (speed, direction, interval)
- Stage 9 (Gauntlet) reuses all existing mechanics with no extra code
- Slightly harder to debug individual parts since logic is centralized

---

## DEC-002: Default Roblox avatar (no StarterCharacter)

**Status**: Accepted
**Date**: 2026-03-27

**Context**: Obby games traditionally let players use their own avatar. Custom characters are better for themed RPGs.

**Decision**: Remove the fairy StarterCharacter and let players use their default Roblox avatar.

**Consequences**:
- Players can show off their avatar customization
- No need to maintain a custom rig
- Accessories and avatar shop items work out of the box
- Cannot control character appearance for visual consistency

---

## DEC-003: Server-authoritative architecture

**Status**: Accepted
**Date**: 2026-03-27

**Context**: Unlike the previous client-only prototype, an obby with leaderboards and a coin economy needs server authority to prevent cheating.

**Decision**: All game logic runs on server scripts. Client only handles UI display. Coins, checkpoints, kills, and shop purchases are validated server-side.

**Consequences**:
- Exploiters cannot fake stage completion or coin gains
- Slightly more complex architecture (RemoteEvents for client-server communication)
- Server load increases with more players (fireball spawning, tween calculations)

---

## DEC-004: Coin economy with DataStore persistence

**Status**: Accepted
**Date**: 2026-03-27

**Context**: Players need a reason to replay. A coin economy encourages grinding and creates a sense of progression.

**Decision**: Award coins on stage completion (tiered: 10/25/50/100), persist via DataStoreService, and offer a shop with power-ups (Stage Skip, Speed Boost, Extra Life).

**Consequences**:
- Players have a reason to replay even after finishing
- DataStore calls require published place (won't work in Studio test without API access)
- Economy can be expanded later (cosmetics, more power-ups)
- Must be careful about coin inflation if stages are too repeatable

---

## DEC-005: Linear stage progression along Z-axis

**Status**: Accepted
**Date**: 2026-03-27

**Context**: Stages need to connect seamlessly so players run through them in order.

**Decision**: All stages are laid out sequentially along the Z-axis (Z=0 to Z~1100), each stage model inside a Stages folder.

**Consequences**:
- Simple mental model for level designers
- Easy to insert stages between existing ones (shift Z offsets)
- The world is long and narrow -- camera and draw distance could become issues at scale
- Players at Stage 10 are ~1100 studs from spawn
