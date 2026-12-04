# Maze_Chase Core Architecture Document

> [English](./Maze_Chase_Architecture.md) | [中文](./Maze_Chase_Architecture.zh-CN.md)
>
> This document is the single source of truth for project architecture, module implementation status, cross-module black-box contracts, and parallel collaboration rules.
> Status tags: **Implemented** / **In Progress** / **TBD**.
> **TBD** indicates items not yet finalized or authorized for implementation and does not represent an approved design.

---

## 1. Project Overview

### 1.1 Basic Information

- **Project Name**: `Maze_Chase`
- **Engine Version**: Unreal Engine 5.8.4
- **Project Type**: Pure Blueprint Project (no C++ `Source/` directory)
- **Presentation**: 2.5D Fixed Orthographic Isometric View (55° pitch, 45° yaw)
- **Development Mode**: AI-Driven Architecture

### 1.2 Roles & Execution Boundaries

- The Project Director owns module planning, interface specifications, asset paths, and acceptance criteria.
- The UE5 Blueprint Execution Programmer implements node graphs, variable configurations, and module logic strictly per approved tasks.
- Do not add unauthorized gameplay mechanics or make design decisions for TBD items.
- Do not auto-create placeholder assets solely because a directory or module placeholder exists.
- Unauthorized refactoring of existing verified modules is out of scope for new module tasks.

### 1.3 Modular Design Principles

- Maintain high cohesion and low coupling via black-box interaction.
- Prefer **Actor Component Black-Box Contracts (`GetComponentByClass`)**, Blueprint Interfaces, and **Event Dispatchers** for cross-module communication.
- Never abuse `Cast To BP_MazeCharacter` or `Cast To BP_MazeGameMode` to create hard cross-module references.
- Encapsulate reusable logic inside Actor Components (`BPC_*`).
- Agree on interface names, input/output parameters, and event responsibilities before implementation.
- Keep out-of-scope scripts, screenshots, reports, and temporary backups out of the project directory.

### 1.4 Base Foundation

- Fixed orthographic isometric camera displaying the full arena without following any character.
- Greybox chase-and-evade maze built from the reference layout: main arena ~`33.6 × 23.8 m`, featuring floor, high walls, jump hurdles, crouch beams, spawn zones, and baseline lighting.
- Starter template character skeleton and animations.
- `WASD` movement (`420 cm/s`), hold `Left Shift` sprint (`700 cm/s`), `Space` jump (`500 cm/s` initial Z velocity with gravity), hold `Left Ctrl` crouch (`180 cm/s`, auto-stand when overhead clearance permits, with crouch idle/walk animations).
- Wall collision blocks characters cleanly.

### 1.5 Confirmed Gameplay Direction & Frozen Baseline Spec (Modules 1–6 + Freeze Hooks Implemented)

- **Core Mode**: **4-Player Cyclic Chase Elimination (1 Player + 3 AI)** + **Fleeing Prey Farming & Growth (Dual-Drive Mode)**.
- **Initial Chase Ring**: Default start places 4 participants into a closed ring `1 → 2 → 3 → 4 → 1` (with `bShuffleRing` reserved for future randomization):
  - **Slot 1 (Top-Left Pocket)**: Player — Bright Gold-White (`MI_Participant_01`)
  - **Slot 2 (Top-Right Pocket)**: AI Direct Chaser (Blinky) — Bright Red (`MI_Participant_02`)
  - **Slot 3 (Bottom-Left Pocket)**: AI Ambush/Intercept (Pinky) — Bright Pink (`MI_Participant_03`)
  - **Slot 4 (Bottom-Right Pocket)**: AI Distance-Scatter (Clyde) — Bright Purple (`MI_Participant_04`)
  - *(High-contrast palette chosen to stay distinct from `L_Maze` cyan walls, orange jump hurdles, and green crouch beams.)*
- **Unified Primary Attack & Polymorphic Skill Router**:
  - Player input: **Left Mouse Button (`IA_Attack`)** passes cursor ground-hit world location (fallback: `ActorLocation + Forward × 300 cm`) into overridable `BP_MazeCharacter::ExecutePrimaryAttack(AimWorldLocation)`.
  - AI triggers the exact same black-box router `BPC_UnifiedAttack::RequestAttackAtLocation(Target.Location)`.
  - If a character mounts any subclass of `BPC_PrimarySkillBase`, `RequestAttackAtLocation` automatically guards with `BPC_ChaseParticipant::bOutIsAlive` (blocking spectate casting) and dispatches polymorphically to `ExecuteSkillAtLocation(AimWorldLocation)`.
  - Otherwise (default prototype melee): executes instant forward sphere trace (`90 cm` forward offset, `70 cm` radius, scaled by `GrowthScale`, with wall-LOS anti-wallbang check, `1.0 s` cooldown, no movement lock, bright green hit / gold whiff debug sphere). Only hits valid assigned targets or fleeing preys.
- **Elimination, Ring Reconnect & End-of-Match Flow**:
  - On valid kill, the eliminated participant immediately **disables collision, input/AI control, movement, and hides** (never immediately destroyed, preventing dangling references); the killer inherits the victim's target and the ring reconnects automatically.
  - At 2 survivors, a mutual duel (`A ↔ B`) decides **1 sole winner**.
  - If the player is eliminated early, the fixed full-map camera remains active to **spectate** until match end; pressing **`R`** or clicking the end-screen **`RESTART (R)`** button reloads the level.
- **AI Driving, Stats & Navigation Boundaries**:
  - Lightweight `ReceiveTick` throttled (`0.15 s`) controller (`BP_MazeAIController`) using `NavMesh` `MoveTo`; all 3 AI share one controller and differentiate Blinky / Pinky / Clyde targeting by `ParticipantId`.
  - **Stat Parity**: AI shares identical base/sprint speeds (`420 / 700 cm/s`) and the exact same attack component as the player.
  - **Navigation Scope**: AI can use both crouch gates and both jump hurdles in `L_Maze` during pursuit or evasion. Pellet and prey routes use regular corridors. See §5.16.
- **Target Indicators**: Dual-layer lightweight cues — top-center HUD live alive chase ring bar + ground-level glowing rings under the player's current target (bright green inner) and hunter (alert red outer).
- **Second Core Drive (Module 6 Implemented — Fleeing Prey & Escalating Growth)**:
  - Upgrades gameplay into a **Dual-Drive Loop ("Farm Fleeing Preys to Grow + Cyclic Elimination")**: passive, non-attacking preys stream staggered out of the Center Red Pen (`Arena_ChaserSpawn`), roam corridors (`200 cm/s`), and flee nearby participants (`320 cm/s`), unifying farming and PvP/PvAI under the same "chase + positioning + active attack" verb.
  - **Decoupled Growth Skeleton**: Independent prey management (`BP_MazePrey`, `BPC_PreyTarget`, `BP_PreyAIController`, `BPC_PreyManager`) and character growth component (`BPC_GrowthProgress`) using an **escalating XP curve** (`[0, 1, 3, 6, 10]` → Lv.1–5, net kills `1 / 2 / 3 / 4`, `GrowthScale` `1.00 ~ 1.60`). Currently scales melee attack reach as a verifiable placeholder; future differentiated skills read `BPC_GrowthProgress` directly with zero coupling to the prey system.
- All 6 core modules and 2 freeze hooks are built, compiled with **0 Errors / 0 Warnings**, and verified end-to-end.

### 1.6 Deferred / Out-of-Scope Items (TBD)

The following items remain TBD for future lanes/iterations and are not pre-authorized for the frozen core:

- Feel & balance tuning during PIE playtesting: attack sphere radius, AI evade trigger/safe hysteresis distances, Pinky look-ahead distance, Clyde scatter threshold/corner, AI sprint timing, prey count/speeds/respawn cooldown, and XP curve numbers.
- Stamina system (currently unauthorized).
- Future production content (now split across the 4 parallel lanes in Section 5): 4 differentiated characters & custom skills (`BPC_PrimarySkillBase` subclasses), stylized environment art & lighting pass, production UMG menus/HUD & full audio/VFX polish, optional `bShuffleRing` enablement, and dynamic obstacles.

---

## 2. Core Directory & Naming Conventions

### 2.1 Project Asset Tree (`Content/Maze/` — 40 Frozen Assets)

```text
Content/Maze/
├── Maps/
│   └── L_Maze.umap
├── Blueprints/
│   ├── BP_MazeCharacter
│   ├── BP_MazePlayerController
│   ├── BP_MazeGameMode
│   ├── BP_MazePrey
│   └── Components/
│       ├── BPC_ChaseParticipant
│       ├── BPC_RingMatchManager
│       ├── BPC_UnifiedAttack
│       ├── BPC_PrimarySkillBase
│       ├── BPC_ChaseTargetIndicators
│       ├── BPC_GrowthProgress
│       ├── BPC_PreyTarget
│       └── BPC_PreyManager
├── AI/
│   ├── BP_MazeAIController
│   └── BP_PreyAIController
├── UI/
│   └── BP_MazeHUD
├── Input/
│   ├── IMC_Maze
│   ├── IA_Sprint
│   ├── IA_Crouch
│   ├── IA_Restart
│   └── IA_Attack
├── Animations/
│   ├── ABP_MazeLocomotion
│   ├── A_CrouchIdle
│   └── A_CrouchWalk
└── Materials/
    ├── M_MazeFloor
    ├── M_MazeWall
    ├── M_MazeTrim
    ├── M_MazeHurdle
    ├── M_MazeBeam
    ├── M_MazeChaser
    ├── M_MazeWarp
    ├── M_ParticipantBase
    ├── MI_Participant_01
    ├── MI_Participant_02
    ├── MI_Participant_03
    ├── MI_Participant_04
    ├── M_TargetRing
    ├── MI_RingTarget
    ├── MI_RingHunter
    └── M_MazePrey
```

Notes:
- All Blueprint, Input, Animation, and Material entries above correspond to `.uasset` files on disk.
- `Content/Characters/` retains starter template skeletal mesh & animation dependencies.
- `Content/Input/` retains starter `IA_Move` and `IA_Jump` dependencies.
- Do not copy engine built-in content unnecessarily, and do not move/rename existing assets without coordination.

### 2.2 Directory Responsibilities

| Directory | Responsibility | Status |
|---|---|---|
| `Content/Maze/Maps/` | Level assets (`L_Maze.umap`) | Exists |
| `Content/Maze/Blueprints/` | Core Actor Blueprints (Character, PC, GameMode, Prey) | Exists |
| `Content/Maze/Blueprints/Components/` | Reusable Actor Component black-box contracts | Exists |
| `Content/Maze/Blueprints/Characters/` | Differentiated character subclasses & skill component subclasses | Reserved (Lane 1) |
| `Content/Maze/Characters/` | Character 3D meshes, skeletons, animations, PBR materials | Reserved (Lane 1) |
| `Content/Maze/AI/` | AI Controllers (`BP_MazeAIController`, `BP_PreyAIController`) | Exists (Lane 2) |
| `Content/Maze/Prey/` | Prey 3D meshes, materials, animations | Reserved (Lane 2) |
| `Content/Maze/Environment/` | Stylized environment meshes, props, textures | Reserved (Lane 3) |
| `Content/Maze/Materials/` | Prototype & production materials/instances | Exists |
| `Content/Maze/UI/` | HUD & UMG Widget Blueprints | Exists (Lane 4) |
| `Content/Maze/Audio/` | BGM & SFX audio cues/MetaSounds | Reserved (Lane 4) |
| `Content/Maze/VFX/` | Niagara particle systems | Reserved (Lane 4) |
| `Content/Maze/Input/` | Maze-specific Input Actions & Mapping Context | Exists |
| `Content/Maze/Animations/` | Prototype `ABP_MazeLocomotion` & crouch animations | Exists |

Event Dispatchers live directly on their owning Blueprint/Component rather than in a separate event directory.

### 2.3 Naming & Hygiene Rules

- `BP_` — Actor / Character Blueprint
- `BPC_` — Actor Component Blueprint
- `BPI_` — Blueprint Interface
- `IA_` / `IMC_` — Input Action / Input Mapping Context
- `WBP_` — UMG Widget Blueprint
- `L_` — Level / Map
- `M_` / `MI_` — Material / Material Instance
- `SK_` / `SM_` — Skeletal Mesh / Static Mesh
- `ABP_` / `A_` — Animation Blueprint / Animation Sequence
- `NS_` / `SFX_` / `BGM_` — Niagara System / Sound Effect / Music
- Always use ASCII English without spaces; remove temporary test nodes upon verification; never commit scratch scripts, logs, screenshots, or raw asset dump packs.

---

## 3. Module Status Tracking & Implementation Records

### 3.1 Base Foundation Modules

| Module | Status | Assets & Responsibilities | Boundary |
|---|---|---|---|
| Base Maze | Implemented | `L_Maze`: ~`33.6 × 23.8 m` greybox arena with 3 obstacle types & spawn pockets | No dynamic obstacle generation |
| Camera | Implemented | `Arena_FixedIsometricCamera`: fixed ortho 55° pitch, 45° yaw, width `4200 cm`, 16:9 | Does not follow any character |
| Base Lighting & Materials | Implemented | Level lighting + 7 greybox materials in `Maze/Materials/` | Final art style deferred to Lane 3 |
| Base Character | Implemented | `BP_MazeCharacter` with template skeleton & `ABP_MazeLocomotion` | Base class for 4 future subclasses |
| Movement / Sprint / Jump / Crouch | Implemented | `WASD` (`420 cm/s`), `Left Shift` (`700 cm/s`), `Space` (`500 cm/s`), `Left Ctrl` (`180 cm/s`, half-height `90 → 60 cm`) | Native `CharacterMovementComponent`; no stamina |
| Wall Collision | Implemented | Level geometry blocking collision | Independent from elimination rules |
| Input & GameMode Setup | Implemented | `BP_MazePlayerController`, `IMC_Maze`, `BP_MazeGameMode` | Core config read-only on feature branches |

### 3.2 Gameplay Modules Overview (Modules 1–6 + Freeze Hooks)

> All cross-module interaction uses **Actor Component Black-Box Interfaces (`GetComponentByClass`) + Event Dispatchers** with **zero `Cast To BP_MazeCharacter` / `Cast To BP_MazeGameMode`**.

| Module | Status | Key Assets | Core Black-Box Responsibility | Notes |
|---|---|---|---|---|
| **1. Participant Identity & Prototype Look** | Implemented | `BPC_ChaseParticipant`, `M_ParticipantBase`, `MI_Participant_01~04`, `BP_MazeCharacter`, `Maze_Spawn_01~04` | Stores `ParticipantId`, `bIsAlive`, `CurrentTarget`, `CurrentHunter`; applies 4 high-contrast colors across all mesh slots; executes idempotent elimination disable/hide; broadcasts `OnRelationChanged` | Verified (Sec. 3.6) |
| **2. 4-Player Cyclic Chase Scheduler** | Implemented | `BPC_RingMatchManager` (on `BP_MazeGameMode`), `IA_Restart` (`R`), `BP_MazePlayerController` | Places player at `Spawn_1` & spawns 3 AI at `Spawn_2~4` using 4-slot `ParticipantClasses`; builds `1→2→3→4→1` ring (`bShuffleRing` reserved); validates authoritative kills, reconnects ring, resolves 2-player duel to 1 winner, handles restart | Verified (Sec. 3.7) |
| **3. Unified Attack & Elimination Check** | Implemented | `BPC_UnifiedAttack` (on `BP_MazeCharacter`), `BPC_PrimarySkillBase`, `IA_Attack` (`LMB`) | Unified primary attack router: routes to mounted `BPC_PrimarySkillBase` subclass (with alive guard) or falls back to default melee (`90 cm` offset, `70 cm` radius, wall-LOS check, `1.0 s` cooldown, `0.35 s / Thickness 8.0` debug sphere); reports hits to `BPC_RingMatchManager::SubmitAttackHit` & `BPC_PreyTarget::TryKillByAttack` | Verified (Sec. 3.8 & 3.12) |
| **4. Maze Navigation & 3-Personality AI** | Implemented | `BP_MazeAIController`, `Arena_NavMeshBounds` + `RecastNavMesh`, `DefaultEngine.ini` | `0.15 s` throttled `ReceiveTick` AI with equal stats (`420 / 700 cm/s`), corridor-only NavMesh (`AgentHeight=180 / Radius=35 / Step=35 / ForceRebuildOnLoad=True`), chase/evade hysteresis (`520 / 820 cm`), 2-player duel lock, and Blinky/Pinky/Clyde targeting; calls `RequestAttackAtLocation(Target.Location)` | Verified (Sec. 3.9) |
| **5. Target Indicators & UI / HUD** | Implemented | `BP_MazeHUD`, `BPC_ChaseTargetIndicators` (on `BP_MazePlayerController`), `M_TargetRing`, `MI_RingTarget`, `MI_RingHunter` | Top-center alive chase ring bar + survivor count + spectate/controls hint; real-time ground rings (green target inner, red hunter outer, concentric in 2-player duel, auto-hidden on spectate); always-visible cursor (`GameAndUI / NoCapture`); end-screen winner card with clickable `RESTART (R)` | Verified (Sec. 3.10) |
| **6. Fleeing Prey & Escalating Growth** | Implemented | `BP_MazePrey`, `BP_PreyAIController`, `M_MazePrey`, `BPC_PreyTarget`, `BPC_PreyManager`, `BPC_GrowthProgress` | Center Red Pen (`Arena_ChaserSpawn`) releases 8 small solid preys (`22 cm` capsule, `Pawn` Block; `200` wander / `320 cm/s` flee; never attack) staggered out the top exit; 1-hit kill via `BPC_UnifiedAttack`; staggered respawn queue in `BPC_PreyManager`; escalating XP (`[0,1,3,6,10]`, `GrowthScale 1.00~1.60`) scales attack reach; HUD displays `LV.X EXP: A/B` | Verified (Sec. 3.11) |
| **7. Production Lanes (4 Parallel Branches)** | In Progress / TBD | Reserved dirs (`Blueprints/Characters/`, `Characters/`, `Prey/`, `Environment/`, `Audio/`, `VFX/`) | 4-lane parallel execution: Characters & Skills, AI & Prey Ecology, Environment Art & Stylization, UI Flow & Audio-Visual Feedback | See Section 5 |

### 3.3 Crouch Implementation Record

- **Status**: Implemented & PIE verified.
- **Input**: `IA_Crouch` (Digital Bool) bound to `Left Control` in `IMC_Maze` (`Started → Crouch`, `Completed/Canceled → UnCrouch`).
- **Native Movement**: `Can Crouch = true`, `Crouched Half Height = 60 cm` (standing `90 cm`), `Max Walk Speed Crouched = 180 cm/s` (crouch overrides sprint cap; auto-stands once overhead clearance is free).
- **Animation**: `ABP_MazeLocomotion` blends `A_CrouchIdle` / `A_CrouchWalk` via `IsCrouching` + `ShouldMove` using standalone project assets mapped to `SK_Mannequin`.
- **Verification**: Verified blocked standing / passable crouching / held crouched under `140 cm` clearance / auto-stand on exit; standing sprint/jump regressions passed.

### 3.4 Arena Layout & Spawn Point Integration (`L_Maze`)

- **Arena Footprint**: ~`33.6 × 23.8 m` rotated `45°` around world Z; outer loop + inner loops; `220 cm` high walls, `135 cm` Center Red Pen wall (open toward screen-up), 2 orange `80 cm` jump hurdles (top-left, bottom-right), 2 green `140 cm` crouch beams (top-right, bottom-left). Regular corridors remain 100% connected even with all 4 shortcuts closed.
- **4 Participant Spawn Points** (`Maze/Gameplay/SpawnPoints`, Tags `MazeSpawn` + `Spawn_1~4`):
  - `Maze_Spawn_01` (Top-Left): `(940.5, -346.5, 100.0)`, `Yaw = -90°`
  - `Maze_Spawn_02` (Top-Right): `(-346.5, 940.5, 100.0)`, `Yaw = 180°`
  - `Maze_Spawn_03` (Bottom-Left): `(162.6, -975.8, 100.0)`, `Yaw = 90°`
  - `Maze_Spawn_04` (Bottom-Right): `(-975.8, 162.6, 100.0)`, `Yaw = 0°`
- **Center Red Pen Nest**: `Arena_ChaserSpawn` at `(-64.3, -64.3, 100.0)`, pen exit point `(247.5, 247.5, 50.0)` facing `Yaw = +45°`.

### 3.5 Greybox Map Organization (`L_Maze.umap`)

- Outliner folders: `Maze/Geometry/HighWalls`, `JumpHurdles`, `CrouchBeams`, `Floor`, `Maze/Camera`, `Maze/Gameplay`, `Maze/Gameplay/SpawnPoints`, `Maze/Navigation`, `Maze/Lighting`.
- Fixed camera `Arena_FixedIsometricCamera`: ortho width `4200 cm`, pitch `-55°`, yaw `45°`, aspect `16:9`.

### 3.6 Module 1 Record — Participant Identity & Prototype Appearance

- **Assets**: `BPC_ChaseParticipant`, `M_ParticipantBase` (`UsedWithSkeletalMesh = True`), `MI_Participant_01~04`, `BP_MazeCharacter`, `Maze_Spawn_01~04`.
- **Owned Variables (`BPC_ChaseParticipant`)**: `ParticipantId (Int=0)`, `bIsAlive (Bool=True)`, `CurrentTarget (Actor)`, `CurrentHunter (Actor)`, `DisplayMaterial (MaterialInterface)`.
- **Public API**: `GetParticipantState` (Pure), `SetRingRelation(NewTarget, NewHunter)`, `ApplyAppearance(InParticipantId, InDisplayMaterial)`, `ApplyElimination(Eliminator)`; Dispatcher: `OnRelationChanged(NewTarget, NewHunter)`.
- **Verification**: 0 errors/warnings; full-slot skeletal mesh material override, deduplicated relation updates, idempotent elimination (`Hidden=True`, `Collision=False`, `MOVE_NONE`), and all 4 tagged spawns verified.

### 3.7 Module 2 Record — 4-Player Cyclic Chase Scheduler

- **Assets**: `BPC_RingMatchManager` (on `BP_MazeGameMode`), `IA_Restart` (`R` in `IMC_Maze.DefaultKeyMappings`), `BP_MazePlayerController`.
- **Owned Variables (`BPC_RingMatchManager`)**: `AliveParticipants (Array<Actor>)`, `bMatchActive (Bool)`, `MatchWinner (Actor)`, `bShuffleRing (Bool=False)`, `ParticipantClass (Class=BP_MazeCharacter)`, `ParticipantClasses (Array<Class<Actor>> = [BP_MazeCharacter × 4])`, `ParticipantMaterials (MI_Participant_01~04)`.
- **Public API**: `InitializeMatch(InPlayerPawn)`, `SpawnOrPlaceAtTag(SpawnTag, ExistingActor, SlotIndex)`, `RebuildRingRelations()`, `SubmitAttackHit(Attacker, Victim) -> Bool`, `QueryAliveParticipants()` (Pure), `RequestRestartMatch()`.
- **Dispatchers**: `OnRingUpdated(AliveCount)`, `OnParticipantEliminated(Victim, Killer, RemainingCount)`, `OnMatchFinished(Winner)`.
- **Verification**: 0 errors/warnings; invalid kills rejected (hitting hunter/non-target/self/while dead/post-match); full lifecycle `1→2→3→4→1` → `1→3→4→1` → `1↔3` → winner `3` verified.

### 3.8 Module 3 Record — Unified Attack & Elimination Check

- **Assets**: `IA_Attack` (`LeftMouseButton` in `IMC_Maze.DefaultKeyMappings`), `BPC_UnifiedAttack` (on `BP_MazeCharacter`), `BPC_PrimarySkillBase`.
- **Owned Variables (`BPC_UnifiedAttack`)**: `AttackForwardOffset (90.0)`, `AttackSphereRadius (70.0)`, `AttackCooldown (1.0)`, `LastAttackTime (-100.0)`, `bShowAttackFeedback (True)`, `AttackObjectTypes ([Pawn])`.
- **Public API**: `CanAttack() -> Bool` (Pure), `IsPathClearToTarget(OwnerActor, CandidateActor) -> Bool`, `RequestAttack() -> bAttackStarted`, `RequestAttackAtLocation(AimWorldLocation) -> bAttackStarted`.
- **Dispatcher**: `OnAttackExecuted(Attacker, bDidEliminate)`.
- **Verification**: 0 errors/warnings; cooldown enforcement, `220 cm` high-wall LOS block, front-vs-back directional hit check, and eliminated-attacker block all passed.

### 3.9 Module 4 Record — Maze Navigation & 3-Personality AI

- **Assets**: `BP_MazeAIController`, `BP_MazeCharacter` (`AIControllerClass = BP_MazeAIController`, `AutoPossessAI = PlacedInWorldOrSpawned`), `Arena_NavMeshBounds` + `RecastNavMesh` in `L_Maze.umap`, `Config/DefaultEngine.ini` (`SupportedAgents` with `bCanWalk=True`, `AgentHeight=180`, `AgentRadius=35`, `AgentStepHeight=35`, `bForceRebuildOnLoad=True`).
- **Owned Variables (`BP_MazeAIController`)**: `DecisionInterval (0.15)`, `EvadeTriggerDistance (520)`, `EvadeSafeDistance (820)`, `bIsEvading (False)`, `PinkyLookAheadDistance (320)`, `PinkyDirectKillDistance (260)`, `ClydeScatterDistance (480)`, `ClydeHomeCorner (-975.8, 162.6, 100.0)`, `AttackTriggerDistance (155)`, `BaseMoveSpeed (420)`, `SprintMoveSpeed (700)`, `SprintChaseDistance (650)`.
- **Public Functions**: `ComputeChaseGoal`, `ComputeEvadeGoal`, `TickAIDecision`.
- **Verification**: 0 errors/warnings; all 3 personalities, chase/evade hysteresis, and 2-player duel lock (`Target == Hunter`) verified.

### 3.10 Module 5 Record — Target Indicators & UI / HUD

- **Assets**: `M_TargetRing`, `MI_RingTarget` (bright green), `MI_RingHunter` (alert red), `BPC_ChaseTargetIndicators` (on `BP_MazePlayerController`), `BP_MazeHUD` (`BP_MazeGameMode.HUDClass`).
- **Cursor Visibility**: `Config/DefaultInput.ini` (`NoCapture` / `DoNotLock`), `BP_MazePlayerController` (`ShowMouseCursor=True`, click/mouseover enabled), `BPC_ChaseTargetIndicators::BeginPlay` (`SetInputMode_GameAndUIEx(DoNotLock, bHideCursorDuringCapture=False)`).
- **Verification**: 0 errors/warnings; green ring tracks target at `Z=3.5`, red ring tracks hunter at `Z=2.5`, both auto-hide on player elimination; end-screen restart verified.

### 3.11 Module 6 Record — Fleeing Prey & Escalating Growth

- **Assets**: `M_MazePrey` (luminous mint-aqua), `BPC_GrowthProgress` (on `BP_MazeCharacter`, zero outbound deps), `BPC_PreyTarget` (on `BP_MazePrey`), `BP_PreyAIController`, `BP_MazePrey` (capsule radius `22 cm`, `Pawn` solid Block), `BPC_PreyManager` (on `BP_MazeGameMode`).
- **Owned Variables**:
  - `BPC_GrowthProgress`: `Experience (0)`, `GrowthLevel (1)`, `MaxGrowthLevel (5)`, `LevelThresholds ([0, 1, 3, 6, 10])`, `ScalePerLevel (0.15)`, `GrowthScale (1.0)`.
  - `BPC_PreyTarget`: `ExpValue (1)`, `MaxHP (1)`, `CurrentHP (1)`, `bIsAlive (True)`.
  - `BP_PreyAIController`: `DecisionInterval (0.2)`, `FleeTriggerDistance (420.0)`, `WanderSpeed (200.0)`, `FleeSpeed (320.0)`.
  - `BPC_PreyManager`: `PreyClass (BP_MazePrey)`, `MaxPreyCount (8)`, `RespawnCooldown (12.0)`, `ReleaseInterval (0.85)`, `NestLocation`, `SpawnedPreys`, `NextRespawnTimes`.
- **Non-Blocking Attack Integration**: `BPC_UnifiedAttack` scales trace offset/radius by `GrowthScale`, calls `BPC_PreyTarget::TryKillByAttack` **without early `Break`** (so preys never body-block a valid target hit), and HUD draws `LV.X   EXP: A/B` (or `MAX`).
- **Verification**: 0 errors/warnings; level-ups verified at kills `[1, 3, 6, 10]`, `GrowthScale = {1:1.0, 2:1.15, 3:1.30, 4:1.45, 5:1.60}`, 8 preys (`22.0 cm` Pawn Block), direct & `RequestAttack` kills award XP cleanly.

### 3.12 Pre-GitHub Freeze Hooks Record (Extension Readiness)

- **Status**: Implemented & verified (0 Errors / 0 Warnings across all 6 touched Blueprints; 5/5 automated regression tests passed).
- **Hook 1 — Polymorphic Primary Attack Skill Router**:
  - Created `Content/Maze/Blueprints/Components/BPC_PrimarySkillBase` with overridable `ExecuteSkillAtLocation(AimWorldLocation: Vector) -> bAttackStarted (Bool)`.
  - Added `BPC_UnifiedAttack::RequestAttackAtLocation(AimWorldLocation) -> bAttackStarted`: queries `GetOwner() -> GetComponentByClass(BPC_PrimarySkillBase)`; if mounted, guards with `BPC_ChaseParticipant::bOutIsAlive` (blocking spectate casting) and calls `ExecuteSkillAtLocation(AimWorldLocation)`; otherwise falls back to default `RequestAttack()`.
  - Added overridable `BP_MazeCharacter::ExecutePrimaryAttack(AimWorldLocation) -> bAttackStarted` and rewired `IA_Attack` to trace cursor ground hit (fallback: `ActorLocation + Forward × 300 cm`) into `ExecutePrimaryAttack`.
  - Upgraded `BP_MazeAIController::TickAIDecision` to call `RequestAttackAtLocation(Target.Location)`.
- **Hook 2 — 4-Slot Differentiated Character Class Array**:
  - Added instance-editable `ParticipantClasses (Array<Class<Actor>>)` on `BPC_RingMatchManager` (defaulting all 4 slots to `BP_MazeCharacter`).
  - Upgraded `SpawnOrPlaceAtTag` with `SlotIndex (Int)` + strongly-typed local `ResolvedClass (Class<Actor>)` with bounds & validity fallback to `ParticipantClass`, and updated all 4 calls in `InitializeMatch` (`0..3`).
- **Collaboration Configs**: Added root `.gitignore` (UE5 standard) and `.gitattributes` (Git LFS for `.uasset`, `.umap`, 3D, textures, audio/video).

---

## 4. Cross-Module Interface & Event Registries

> **Architectural Constraint**: All cross-module calls use **Actor Component Black-Box Contracts (`GetComponentByClass`) + Event Dispatchers**. Hard `Cast To BP_MazeCharacter` / `Cast To BP_MazeGameMode` references are forbidden.

### 4.1 Actor Component Public Contract Registry

| Asset Path | Public Function / Property | Callers | Host / Owner | Inputs | Outputs | Contract & Usage Constraints | Status |
|---|---|---|---|---|---|---|---|
| `Content/Maze/Blueprints/Components/BPC_ChaseParticipant` | `GetParticipantState` | `BPC_RingMatchManager`, `BP_MazeAIController`, UI | `BPC_ChaseParticipant` (on Character) | None | `OutParticipantId (Int)`, `bOutIsAlive (Bool)`, `OutCurrentTarget (Actor)`, `OutCurrentHunter (Actor)` | Pure read-only query of ID, alive flag, and chase/evade pointers | Implemented |
| `Content/Maze/Blueprints/Components/BPC_ChaseParticipant` | `SetRingRelation` | `BPC_RingMatchManager` | `BPC_ChaseParticipant` | `NewTarget (Actor)`, `NewHunter (Actor)` | None | Pushes updated target/hunter after ring build or reconnect; deduplicates and broadcasts `OnRelationChanged` | Implemented |
| `Content/Maze/Blueprints/Components/BPC_ChaseParticipant` | `ApplyAppearance` | `BPC_RingMatchManager` | `BPC_ChaseParticipant` | `InParticipantId (Int)`, `InDisplayMaterial (MaterialInterface)` | None | Assigns participant ID and overrides all skeletal mesh material slots with prototype color | Implemented |
| `Content/Maze/Blueprints/Components/BPC_ChaseParticipant` | `ApplyElimination` | `BPC_RingMatchManager` | `BPC_ChaseParticipant` | `Eliminator (Actor)` | None | Idempotently disables collision/input/movement, hides actor, and clears target/hunter | Implemented |
| `Content/Maze/Blueprints/Components/BPC_UnifiedAttack` | `RequestAttack` / `CanAttack` | `BPC_UnifiedAttack::RequestAttackAtLocation` | `BPC_UnifiedAttack` (on Character) | None | `bAttackStarted (Bool)` / `bCanAttack (Bool)` | Default melee attack & cooldown check when no custom `BPC_PrimarySkillBase` subclass is mounted | Implemented |
| `Content/Maze/Blueprints/Components/BPC_UnifiedAttack` | `RequestAttackAtLocation` | `BP_MazeCharacter::ExecutePrimaryAttack`, `BP_MazeAIController::TickAIDecision` | `BPC_UnifiedAttack` (on Character) | `AimWorldLocation (Vector)` | `bAttackStarted (Bool)` | Unified attack router: if a `BPC_PrimarySkillBase` child is mounted, checks `bOutIsAlive` and dispatches to `ExecuteSkillAtLocation`; else runs default `RequestAttack()` | Implemented |
| `Content/Maze/Blueprints/Components/BPC_PrimarySkillBase` | `ExecuteSkillAtLocation` | `BPC_UnifiedAttack::RequestAttackAtLocation` | `BPC_PrimarySkillBase` (base for custom skills) | `AimWorldLocation (Vector)` | `bAttackStarted (Bool)` | Polymorphic virtual skill hook: override in child skill components, read `BPC_GrowthProgress`, and call `SubmitAttackHit` / `TryKillByAttack` | Implemented |
| `Content/Maze/Blueprints/BP_MazeCharacter` | `ExecutePrimaryAttack` | `BP_MazeCharacter` (`IA_Attack` cursor hit, fallback forward `300 cm`) | `BP_MazeCharacter` (overridable by subclasses) | `AimWorldLocation (Vector)` | `bAttackStarted (Bool)` | Character-level overridable primary attack entry; defaults to calling `BPC_UnifiedAttack::RequestAttackAtLocation` | Implemented |
| `Content/Maze/Blueprints/Components/BPC_RingMatchManager` | `ParticipantClasses` (editable 4-slot array) | Editor config / `SpawnOrPlaceAtTag(SlotIndex)` | `BPC_RingMatchManager` (on `BP_MazeGameMode`) | 4× `Class<Actor>` (default 4× `BP_MazeCharacter`) | Spawns per-slot class | Spawns slot `0..3` character subclass at `Spawn_1..4`; safely falls back to `ParticipantClass` if empty/invalid | Implemented |
| `Content/Maze/Blueprints/Components/BPC_RingMatchManager` | `SubmitAttackHit` | `BPC_UnifiedAttack`, custom skill components | `BPC_RingMatchManager` (on `BP_MazeGameMode`) | `Attacker (Actor)`, `Victim (Actor)` | `bEliminationAccepted (Bool)` | Authoritative kill check: verifies both alive and `Victim == Attacker.CurrentTarget`, then eliminates, reconnects ring, and evaluates victory | Implemented |
| `Content/Maze/Blueprints/Components/BPC_RingMatchManager` | `QueryAliveParticipants` | UI, `BP_MazePlayerController`, `BP_MazeAIController`, `BP_PreyAIController` | `BPC_RingMatchManager` | None | `OutAliveActors (Array<Actor>)`, `OutAliveCount (Int)`, `bOutMatchActive (Bool)`, `OutWinner (Actor)` | Pure read-only query of live roster, count, active state, and match winner | Implemented |
| `Content/Maze/Blueprints/Components/BPC_RingMatchManager` | `RequestRestartMatch` | `BP_MazePlayerController` (`R`), End-screen UI | `BPC_RingMatchManager` | None | None | Reloads the active level cleanly | Implemented |
| `Content/Maze/Blueprints/Components/BPC_PreyTarget` | `TryKillByAttack` | `BPC_UnifiedAttack`, custom skill components | `BPC_PreyTarget` (on `BP_MazePrey`) | `Killer (Actor)` | `bKilled (Bool)` | 1-hit kills prey, grants XP to `Killer`'s `BPC_GrowthProgress`, hides/disables prey, and broadcasts `OnPreyKilled` | Implemented |
| `Content/Maze/Blueprints/Components/BPC_PreyTarget` | `RespawnAtLocation` | `BPC_PreyManager` | `BPC_PreyTarget` | `NewLocation (Vector)`, `NewRotation (Rotator)` | None | Reactivates prey at the Center Red Pen with restored visibility, collision, and movement | Implemented |
| `Content/Maze/Blueprints/Components/BPC_GrowthProgress` | `AddExperience` | `BPC_PreyTarget` | `BPC_GrowthProgress` (on Character) | `Amount (Int=1)` | `bLeveledUp (Bool)`, `OutNewLevel (Int)` | Adds XP, recomputes level & `GrowthScale` from escalating `LevelThresholds`, and fires growth dispatchers | Implemented |
| `Content/Maze/Blueprints/Components/BPC_GrowthProgress` | `GetGrowthState` | `BPC_UnifiedAttack`, `BP_MazeHUD`, custom skill components | `BPC_GrowthProgress` | None | `OutExperience (Int)`, `OutNextLevelThreshold (Int)`, `OutGrowthLevel (Int)`, `OutGrowthScale (Real)`, `bOutIsMaxLevel (Bool)` | Pure read-only query for growth progression and skill scaling | Implemented |
| `Content/Maze/Blueprints/Components/BPC_PreyManager` | `SpawnMazePreys` | `BPC_PreyManager::BeginPlay` | `BPC_PreyManager` (on `BP_MazeGameMode`) | None | `OutSpawnedCount (Int)` | Sole owner of the Center Red Pen (`Arena_ChaserSpawn`), staggered release, 8-prey cap, and respawn queue | Implemented |

### 4.2 Event Dispatcher Registry

| Event Name | Owner | Trigger Condition | Parameters | Subscribers | Binding Convention | Status |
|---|---|---|---|---|---|---|
| `OnRelationChanged` | `BPC_ChaseParticipant` | Target or hunter changes via `SetRingRelation` (including clear on elimination) | `NewTarget (Actor)`, `NewHunter (Actor)` | `BP_MazeAIController`, local indicator layer | Listen to own component only; zero GameMode coupling | Implemented |
| `OnRingUpdated` | `BPC_RingMatchManager` | Initial ring built or reconnected after elimination | `AliveCount (Int)` | UI / HUD, ring observers | Bind on `BeginPlay`/`Construct`; unbind on `EndPlay`/`Destruct` | Implemented |
| `OnParticipantEliminated` | `BPC_RingMatchManager` | Valid attack eliminates a participant | `Victim (Actor)`, `Killer (Actor)`, `RemainingCount (Int)` | UI / HUD, audio/VFX feedback | Read-only consumer; never mutate manager state | Implemented |
| `OnMatchFinished` | `BPC_RingMatchManager` | Alive count drops to 1 | `Winner (Actor)` | `BP_MazeGameMode`, end-screen UI, controllers | Triggers end-of-match UI & restart flow | Implemented |
| `OnAttackExecuted` | `BPC_UnifiedAttack` | Default melee attack passes cooldown and executes | `Attacker (Actor)`, `bDidEliminate (Bool)` | Animation / VFX / SFX presentation layer | Decouples combat rules from visual/audio feedback | Implemented |
| `OnExperienceGained` | `BPC_GrowthProgress` | Character gains XP from killing a prey | `OwnerActor (Actor)`, `NewExperience (Int)`, `CurrentLevel (Int)` | UI / SFX / kill feedback | Read-only consumer | Implemented |
| `OnGrowthLevelChanged` | `BPC_GrowthProgress` | XP crosses next escalating threshold and levels up | `OwnerActor (Actor)`, `NewLevel (Int)`, `NewGrowthScale (Real)` | Custom skill components, level-up VFX/SFX | Allows differentiated skills to react immediately on level-up | Implemented |
| `OnPreyKilled` | `BPC_PreyTarget` | Prey is killed and enters disabled/hidden state | `PreyActor (Actor)`, `Killer (Actor)` | `BPC_PreyManager` (enqueues staggered respawn) | Keeps individual preys decoupled from Center Red Pen nest logic | Implemented |

---

## 5. 4-Lane Parallel Collaboration & Anti-Conflict Quick-Reference (Frozen Baseline)

> Core Dual-Drive Gameplay (Modules 1–6) and the 2 extension hooks (`BPC_PrimarySkillBase` + `RequestAttackAtLocation`, `ParticipantClasses[4]`) are frozen on `main` with 0 Errors / 0 Warnings.
> Remaining production work is divided into **4 independent parallel lanes**, each developing on its own feature branch and merging back into `main` in small increments.

### 5.1 4-Lane Responsibilities, Branches & Exclusive Directories

| Lane | Suggested Branch | Core Deliverables | Exclusive Writable Directories | Primary Black-Box Contracts Used |
|---|---|---|---|---|
| **Lane 1: Characters & Differentiated Skills** (3D Asset Pipeline + 4 Character Skills) | `feat/characters` | Full 3D character asset pipeline for 4 characters (concept → 3D generation/topology/PBR → rigging/retargeting → UE5 import) + 4 differentiated skills (e.g. stretchy arm toward cursor, rhino ground-slam AOE), delivered as `BP_MazeCharacter` & `BPC_PrimarySkillBase` subclasses | `Content/Maze/Blueprints/Characters/`<br>`Content/Maze/Characters/`<br>*(optional per-character subfolders under `Animations/`)* | Subclass `BP_MazeCharacter` & `BPC_PrimarySkillBase` (override `ExecuteSkillAtLocation`); read `BPC_GrowthProgress::GetGrowthState`; call `BPC_RingMatchManager::SubmitAttackHit` & `BPC_PreyTarget::TryKillByAttack` |
| **Lane 2: AI Strategy & Prey Ecology** (AI Brain + Prey 3D Assets & Behavior) | `feat/ai-prey` | Smarter AI chase/evade/farming decision-making, stronger 3-personality contrast, optional shortcut navigation; fleeing prey 3D model/materials/animations/reactions & spawning balance | `Content/Maze/AI/`<br>`Content/Maze/Prey/`<br>`Content/Maze/Blueprints/BP_MazePrey` | Read `BPC_ChaseParticipant::GetParticipantState`, `BPC_RingMatchManager::QueryAliveParticipants`, `BPC_GrowthProgress::GetGrowthState`; attack via `BPC_UnifiedAttack::RequestAttackAtLocation` |
| **Lane 3: Environment Art & Stylization** (Level Visuals, Materials, Lighting & Mood) | `feat/scene-art` | Stylized visual overhaul of `L_Maze`: floor, high walls, 80 cm jump hurdles, 140 cm crouch beams, Center Red Pen nest, lighting & post-processing | `Content/Maze/Environment/`<br>`Content/Maze/Materials/` *(scene materials)*<br>`Content/Maze/Maps/L_Maze.umap` *(**ONLY branch allowed to save the level**)* | Respect Section 5.3 protected logical anchors; decouple decorative mesh visuals from clean collision; preserve full corridor NavMesh connectivity |
| **Lane 4: UI Flow & Audio-Visual Feedback** (HUD / Menus + Audio / VFX / Feel) | `feat/ui-audio` | Start menu, pause/controls screen, polished UMG HUD (ring bar, growth bar, spectate banner, end card), upgraded target rings, plus full BGM/SFX and Niagara VFX | `Content/Maze/UI/`<br>`Content/Maze/Audio/`<br>`Content/Maze/VFX/`<br>`Content/Maze/Materials/` *(`M_TargetRing` / `MI_Ring*`)* | Read `QueryAliveParticipants`, `GetParticipantState`, `GetGrowthState`; bind all 8 Event Dispatchers; call `RequestRestartMatch` on restart button |

### 5.2 Shared Core Read-Only Red Lines (Prevent Binary Conflicts)

UE5 `.uasset` and `.umap` files are binary and cannot be text-merged. During parallel work, the following **shared core assets and configs are read-only on feature branches** (any required contract change must be synced in team chat and applied centrally on `main` first):

- **Core Base Blueprints**: `BP_MazeGameMode`, `BP_MazeCharacter` (base), `BP_MazePlayerController`, `BPC_RingMatchManager`, `BPC_ChaseParticipant`, `BPC_UnifiedAttack`, `BPC_PrimarySkillBase`, `BPC_GrowthProgress`, `BPC_PreyManager`, `BPC_PreyTarget`, and `BP_MazeHUD` (exclusive to Lane 4).
- **Input & Global Configs**: `Content/Maze/Input/IMC_Maze`, `IA_*`, `Config/DefaultEngine.ini`, `Config/DefaultInput.ini`, `Maze_Chase.uproject`.
- **4-Slot Wiring Handoff**: After Lane 1 merges its 4 character subclasses (`BP_MazeCharacter_*`) into `main`, `BPC_RingMatchManager.ParticipantClasses[0..3]` is populated centrally on `main` so Lane 1 never modifies `BPC_RingMatchManager`.

### 5.3 `L_Maze.umap` Protected Logical Anchors (Mandatory for Lane 3)

Do **not** delete, rename, or alter the Tags/settings of these logical Actors during environment art work:

| Outliner Path / Actor Name | Required Tag / Configuration | Owning System & Failure Mode |
|---|---|---|
| `Maze/Gameplay/SpawnPoints/Maze_Spawn_01` ~ `04` | Tags: `MazeSpawn` + `Spawn_1` ~ `Spawn_4` | `BPC_RingMatchManager` locates all 4 opening spawns by Tag; removing/altering collapses spawns to world origin |
| `Maze/Gameplay/Arena_ChaserSpawn` | Centered inside Red Pen with unobstructed top exit | `BPC_PreyManager` nest anchor for initial release & staggered respawn |
| `Maze/Navigation/Arena_NavMeshBounds` + `RecastNavMesh` | `AgentHeight=180`, `AgentRadius=35`, `StepHeight=35`, `RuntimeGeneration=Dynamic`, `ForceRebuildOnLoad=True` | Drives AI & prey corridor pathing; press **`P`** after art swaps to verify green NavMesh covers all regular corridors without crossing hurdles/beams |
| `Maze/Camera/Arena_FixedIsometricCamera` | Fixed 55° ortho full-arena framing | Ensure tall decorative wall tops do not occlude corridors or character silhouettes |
| Obstacle Clearance | High walls impassable; 2 jump hurdles `80 cm` tall; 2 crouch beams `140 cm` clear height | Disable complex collision on decorative art meshes and keep clean blocking boxes to preserve jump/crouch feel |

### 5.4 Standard Integration Steps for Differentiated Characters & Skills (Zero Base Edits)

1. In `Content/Maze/Blueprints/Characters/`, right-click `BP_MazeCharacter` → **Create Child Blueprint Class** (e.g. `BP_MazeCharacter_Rubber`).
2. Swap its Skeletal Mesh, AnimBP, and Materials *(if custom characters should not be overridden by prototype 4-color materials at match start, handle via a centralized main toggle or per-character display setup)*.
3. In `Content/Maze/Blueprints/Characters/`, right-click `BPC_PrimarySkillBase` → **Create Child Blueprint Class** (e.g. `BPC_Skill_RubberArm`):
   - Override **`ExecuteSkillAtLocation(AimWorldLocation) -> bAttackStarted`**;
   - Query `GetOwner() -> GetComponentByClass(BPC_GrowthProgress) -> GetGrowthState()` to scale range/radius with `OutGrowthLevel` / `OutGrowthScale`;
   - On hitting a participant, call `GetGameMode -> GetComponentByClass(BPC_RingMatchManager) -> SubmitAttackHit(GetOwner(), HitActor)`;
   - On hitting a prey, call `HitActor -> GetComponentByClass(BPC_PreyTarget) -> TryKillByAttack(GetOwner())`.
4. Mount `BPC_Skill_RubberArm` onto `BP_MazeCharacter_Rubber`:
   - Zero base Blueprint edits required — **both Player LMB cursor ground hits and AI target attacks** automatically route `AimWorldLocation` into `ExecuteSkillAtLocation`, with built-in spectate-death protection.

### 5.5 Git / Git LFS Collaboration Discipline

1. Standard UE5 `.gitignore` (ignores `Saved/`, `Intermediate/`, `DerivedDataCache/`, `Binaries/`) and `.gitattributes` (tracks `.uasset`, `.umap`, 3D, textures, audio/video in Git LFS) are configured at the repository root.
2. Every teammate must run `git lfs install` before cloning so binary assets download cleanly via LFS.
3. **Small Frequent Merges**: Open PRs to `main` every 2–3 days per verifiable milestone; sync latest `main` first, compile all modified Blueprints with **0 Errors / 0 Warnings**, and playtest 1 full PIE match in `L_Maze`.
4. Always **close Unreal Editor** before switching branches, pulling, or merging to avoid locked `.uasset` files or AssetRegistry corruption.

### 5.6 Lane 3 Record — Underworld Environment Art

- **Status**: Throne Room is the playable scene-art version of `L_Maze`, developed on `feat/scene-art` with UE 5.8.4.
- **Approved scope**: restyle the existing maze toward the reviewed Greek-underworld concept and manage new art under a dedicated folder alongside Camera/Gameplay.
- **Asset paths**: `Content/Maze/Environment/Underworld/{Meshes,Materials,Textures,Blueprints}/`; original texture source at `SourceArt/Environment/Underworld/T_UnderworldStone.png`.
- **Outliner root**: `Maze/StylizedEnvironment/`. Subfolders: `Architecture/{WallBacking,StoneCourses,Coping,GoldInlay,Pilasters,Friezes}`, `Floor`, `FloorDetails`, `Altar/{GatePiers,Frieze,SummoningSeal}`, `Traversal/{JumpHurdles,CrouchGates}`, `Perimeter/{Foundation,Columns,Banners,GuardianReliefs}`, `Props/Braziers`, `Lighting`, `Atmosphere/{DistantColumns,RockSilhouettes}`.
- **Implemented presentation**: staggered beveled stone courses, coping and angular bronze/gold inlays, varied large floor pavers, oxblood soul altar, warm bronze jump barriers, verdigris crawl-gate accents, exterior columns, notched banners, guardian reliefs, four animated soul-fire braziers, and a dark surrounding abyss. The second pass added chipped coping variants, wall piers and friezes, softer floor joints, a layered altar with an amber-lit summoning seal, and a stepped foundation.
- **Reusable resources**: nine Static Mesh assets, three parameterized master materials, twenty-four material instances, one imported texture, and `BP_UnderworldInstances` (Actor with `VisualInstances`, an Instanced Static Mesh component). 1,609 mesh instances are stored in 68 groups. Eight Point Lights bring the art Actor count to 76. The visual Blueprint has no gameplay event logic.
- **Protected gameplay boundary**: original 201 Actors keep their transforms, Tags, folder paths, mesh references, and collision modes. Original `Maze/Geometry` components are invisible but continue to supply collision; the new visual skin has no collision and cannot affect navigation. Jump barriers remain 80 cm; crawl clearance remains 140 cm. Camera, spawn anchors, pen exit, chase rules, input, character assets, AI assets, and global config are unchanged. Prototype spawn text renderers are hidden. Existing sun/ambient colors and intensities are adjusted without relocating those Actors.
- **Texture provenance**: created with the built-in ImageGen tool. Final prompt: a seamless neutral blue-gray/violet-gray hand-painted stone albedo surface, broad painterly mineral patches, sparse hairline fissures, uniform illumination, no bricks/grout/symbols/perspective/text. Materials tint the shared source per surface; gameplay never displays the concept image as a backdrop.
- **Initial-pass verification**: save/reload preserved all 76 art Actors and 1,609 instances; protected-Actor comparison found no transform/Tag/folder/mesh/collision changes; all four spawn positions project onto navigation and all four cyclic spawn-to-next-spawn ordinary-corridor paths are complete. A sampled PIE match showed all three AI moving, prey release/movement, ring reduction from four participants to one winner, and no navigation-building lock. In-editor rendering was inspected at the original fixed-camera framing.
- **Known limitation**: pre-existing `BP_MazeAIController` null-target runtime errors during elimination are not repaired by this scene-art pass. No standalone packaging or performance guarantee is claimed.
- **Set dressing pass**: `Maze/StylizedEnvironment/SetDressing/{AltarApron,AltarVessels,PassageInlays,PerimeterSupports}` reuses the existing stone, oxblood, and bronze assets. The pass adds 87 decorative instances in 12 Actors for a scene total of 1,696 mesh instances in 80 groups and eight Point Lights.
- **Asphodel pass**: `Maze/StylizedEnvironment/Asphodel/{LavaLake,LeftBank,RightBank,FrontShore}` adds an animated emissive lava surface, fractured rock shelves, rubble, column ruins, fired-clay offerings, and four new side braziers. The 215 added mesh instances use 47 groups and four new Point Lights. Material overrides in `Content/Maze/Environment/Asphodel/Materials/` produce the ash and basalt palette while reusing the underlying Underworld meshes and master materials. The lake and other visual meshes use no collision and do not affect navigation.
- **Throne Room pass**: `Maze/StylizedEnvironment/ThroneRoom/` contains jade dado panels, bronze inlays, corner columns, a stylized river material, the two dressed banks, and altar lighting. It recolors the existing visual shell and hides the earlier lava and volcanic set dressing. The floor plan uses the existing collision geometry. The original pass added 72 mesh groups and six lights. The perimeter cleanup hid the river surface, abyss backdrop, and colored exterior fill. Two adjoining torch platforms and the four lowered corner columns frame the arena. `ThroneRoom/Background/` adds a recessed stone foundation, low rear outcrops, and side rubble. The background pieces use the existing meshes and are decorative, with collision and navigation influence disabled.
- **Architectural details**: `ThroneRoom/ArchitecturalDetails/` groups the front cornice, pilasters, and roundel panels under `FrontWall`; the broken gate, twin braziers, urn niche, and relief pier under `Landmarks`; and the central frieze, offering bases, and mosaic borders under `Altar`. The pass reuses the project’s existing meshes and materials. The new decoration has no collision or navigation influence.
- **Paving and ruin details**: `ThroneRoom/Finishing/` groups four pavement patterns under `FloorZones`, the broken arch, fallen shaft, and stepped colonnade under `SideRuins`, wall-foot rubble and terracotta fragments under `Wear`, and four warm point lights under `AccentLighting`. The dressing reuses project assets. Decoration collision and navigation influence are disabled.
- **Third-party credit**: Stay Retro, [Ancient Greek Throne Room – Stylized 3D Environment Pack, free demo](https://stay-retro.itch.io/ancient-greek-throne-room-stylized-3d-environment-pack), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The project uses the demo banner, closed chest, and Trim Sheet 3 textures. The models were placed and scaled in the level, and the atlas was assigned to a new Unreal material. The other meshes reuse the project’s existing resources.
- **Editor review**: open `L_Maze`, inspect `Maze/StylizedEnvironment`, wait for NavMesh generation, then Play. Use the `VisualInstances` component to adjust grouped art. Do not delete the hidden original collision geometry, and move collision and art together if the layout changes later.

### 5.7 Character 02 — Aegean Wind-Fox Scout

- `Content/Maze/Characters/02_WindFox/` holds the character's `Meshes`, `Materials`, `Animations`, and `Blueprints`. `BP_Warden_WindFox` inherits `BP_MazeCharacter` and mounts `BPC_Skill_WindDash`, a child of `BPC_PrimarySkillBase`.
- Locomotion uses the approved Meshy `Walking` clip. `AM_Fox_WindDash` uses `slide_light` with its horizontal hip motion removed. Jump, crouch, run, sprint, and idle use the Fox skeleton. The locomotion Blend Space samples the Fox idle at zero speed. A rendered PIE test verified the relaxed standing loop, normal walking, and the return to idle after movement. Death animation is deferred.
- Player and AI dispatch through `RequestAttackAtLocation`. Wind Dash sweeps the character capsule over a base 380 cm in 0.40 s and has a 0.95 s cooldown. Growth scales the distance up to 700 cm and the sweep radius from 70 cm up to 130 cm. Pawn hits are checked along resolved movement, then passed through the existing line-of-sight, ring, and prey rules.
- In `L_Maze` PIE, the role reached 380 cm in open space, stopped at a wall, and reached 425.6 cm at 1.12× growth. A dash eliminated the assigned quarry, preserved a non-quarry character, and awarded XP for prey. A base character inherited the Fox mesh, montage, and dash. Ram inherited and executed the dash, but its current `MorphMeshRef` was unset and the appearance stayed Ram.
- For review, open the original `Maze_Chase.uproject` while on `feat/wardens` and press Play. This branch sets the GameMode player pawn to Fox for review. The mesh and all seven clips use centimeter-scaled FBX transforms. The 170 cm imported height, shared skeletal-mesh material usage, and spawn visibility were checked in a rendered `L_Maze` PIE session.
- The Wind Dash presentation lives in `02_WindFox/VFX/`. `BP_VFX_FoxWindMark` renders four shapes through `M_VFX_FoxWind`: opening ring, leading crescents, short trails, and fading stop fragments. The material exposes the ink, wind, and foam colors.
- The skill sends visual updates when it starts, after each resolved capsule sweep, and when it stops. The trail is sampled from traveled positions and each mark expires on its own lifetime. On a wall hit, the leading crescent is removed immediately and the residual fragments dissolve at the stop position.
- The leading crescents now crest in the first tenth of a second. A subdivided wind surface lets the material lift both wings in world space. As the leading flash folds back, the trail strips lift, separate, and break up at different rates.
- Wind-Fox Silhouette gives the first beat of Wind Dash a raised folded fox mask. An asymmetric ear silhouette, a short bright rim, and three glints peak at launch. The separable folds resolve into the high and low wind strips as they fade. These timings use the same material clock as the earlier wind marks.

### 5.8 Character 03 — Astrolabe Herald asset import

- The 66-bone, centimeter-scaled mesh and skeleton are under `Content/Maze/Characters/03_AstrolabeHerald/Meshes/`. The `MI_Herald_LC` material instance binds the Meshy base color to the shared Ligne Claire material.
- The seven imported clips are Idle_9, Walking, Running, Lean_Forward_Sprint_inplace, Regular_Jump, Cautious_Crouch_Walk_Forward_inplace, and mage_soell_cast_3. The cast is retimed into `AS_Herald_SolarCast` and `AM_Herald_SolarCast` (0.667 s), with source frame 31 at 0.20 s for the push gesture.
- The alternate cast and death animation are retained in the source FBX. This pass prepares assets for the character and skill Blueprints.
- `BP_Warden_AstrolabeHerald` uses `ABP_AstrolabeHerald` and `BS_Herald_Locomotion` for standard movement. The Solar Beam component plays the cast montage and releases after 0.20 s with a 1.15 s cooldown. A WorldStatic line trace clips a base 560 cm beam to the first blocker. A sphere sweep with a base radius of 55 cm gathers pawns, and the shared chase rules and line-of-sight check resolve valid hits.
- At the Herald milestone, the branch preview used Herald for the player, WindFox for slot 2, and Ram Colossus for slots 3 and 4. Both class lookups in `SpawnOrPlaceAtTag` now read the actual slot index.

### 5.9 Warden model scale

- The Ram, WindFox and Herald Blueprints set the visible `Mesh` scale to `1.2` on all axes. The local Z offset is calibrated from the capsule base. The actor scale, movement capsule and orthographic framing retain their existing settings.

### 5.10 Solar Beam visuals and skill growth

- `BP_VFX_HeraldSolarMark` and `M_VFX_HeraldSolar` live under `Content/Maze/Characters/03_AstrolabeHerald/VFX/`. The component cues the collapsing astrolabe when it starts the 0.20 s timer. After the WorldStatic trace it passes the final endpoints and wall normal to the visual graph before resolving targets. Two crossed beam planes, a ground afterglow, and a wall-normal fan use the same timed emissive material. All effect actors have finite lifetimes and their meshes use `NoCollision`.
- Both skills use the current six-level `BPC_GrowthProgress` scale of `1.00 / 1.12 / 1.28 / 1.50 / 1.80 / 2.20`. Wind Dash distance and sweep radius are `min(380 × GrowthScale, 700)` and `min(70 × GrowthScale, 130)` cm. Its trail records resolved movement. Solar Beam range and sweep radius are `560 × GrowthScale` and `55 × sqrt(GrowthScale)` cm. The material spans the resolved range; the charge astrolabe scales by `sqrt(GrowthScale)`.

### 5.11 Character 04 — Disc Architect playable

- The Disc Architect assets live under `Content/Maze/Characters/04_DiscArchitect/`. The 36-bone skeleton drives idle, walk, run, sprint, jump, crouch walk and a 0.60 s cast derived from the first sweep of `Right_Hand_Sword_Slash`. The source FBX retains the alternate walk and death clip.
- `BP_Warden_DiscArchitect` inherits shared character movement at the 1.2× mesh scale. `BPC_Skill_HourglassRift` clamps cursor placement to `520 × GrowthScale` cm, projects onto walkable-height ground, then resolves the existing ring and prey rules after 0.35 s in a disk of radius `155 × GrowthScale` cm. Cooldown is 1.15 s. The player target is captured at detonation, so that one blast can also resolve prey without chaining through reassigned player targets. The cast animation and damage resolve independently of the visual actors.
- `BP_MazeGameMode` uses the Disc Architect for the player, WindFox for slot 2, Astrolabe Herald for slot 3, and Ram Colossus for slot 4.

### 5.12 Hourglass Rift visuals

- `BP_VFX_ArchitectRiftMark` and `M_VFX_ArchitectRift` live under `Content/Maze/Characters/04_DiscArchitect/VFX/`. An accepted cast starts the fixed-radius violet warning ring, contracting hourglass and brass countdown at `LastRiftPoint`. The material uses the configured 0.35 s timer as its warning duration. Its outer edge matches `LastRiftRadius` at each level.
- The living-caster branch in `DetonateHourglassRift` cues the collapsing ground marks, outward shards and crossed pillar when it resolves the blast. The material owns the phase curves. The visual actors use no collision and expire after their marks have faded.

### 5.13 Project tuning branch

- The four active jump clips run for about 1.0 s. Their poses use the physics jump for vertical travel, with only a small local pelvis compression. The original 500 cm/s jump velocity and gravity are shared as before. Review each imported clip at the jump apex to verify the visible head-to-pelvis distance, foot clearance, and the return to idle after landing.
- The Architect's `RiftDetonationDelay` sets the warning material and blast timer to 0.55 s. Rift range, radius and cooldown use the existing values.
- Ram Slam impact is at 0.38 s. The charge warning and montage match that timing. The slam uses its existing overlap radius and accepts targets across walls. The ring still decides which player is the valid quarry.
- Wind Dash grants attack protection for its movement window. The ring rejects player hits while the protection source is active. The dash clears it on finish, collision or interruption. The same component path covers a borrowed Wind Dash.

### 5.14 UI/audio integration

- The integration branch starts from `test/project-tuning`. `BP_MazeHUD` retains character selection, the sprint energy bar, and inherited-skill feedback.
- The growth card adapts the UI branch's lower-left layout, brass XP accents, and progress bar to the current HUD. It reads `BPC_GrowthProgress::GetGrowthState` from the possessed character each time it draws. Level, XP, the next threshold and the max-level indicator therefore belong to the current pick.
- `BGM_MazePulse` comes from UI PR #3 (commit `4a6e789`). The HUD starts one instance when the match begins and stops it when the HUD ends. An arena restart returns to selection, and the next match creates a fresh instance.

### 5.15 Chase strip and lower HUD

- `Content/Maze/UI/WBP_MazeChaseStrip.uasset` reuses the UI branch's original `ChaseStrip` designer hierarchy. It displays the remaining count and chase order. `BP_MazeHUD` creates it when a match starts, supplies the current participant IDs from the ring manager, and removes it when the HUD ends.
- With three or four participants, the order repeats the first surviving ID to show the closing link. With two, the double arrow represents the mutual chase.
- The energy meter and inherited right-click skill share a card to the right of the lower-left growth card. Both cards use the same height and viewport scaling. The HUD reads energy and inherited-skill state from `BPC_SprintEnergy` and `BPC_SkillInheritance` on the controlled character.

### 5.16 Opponent AI and spirit prey integration

- `Content/Maze/AI/BP_MazeAIController.uasset` uses the version from AI PR #5 (`7db00be`). The controller rotates AI personalities and weighs pursuit, evasion, pellet routes, and prey. Pursuit and evasion can use the two crouch gates and two jump hurdles in `L_Maze`.
- `BP_PreyAIController` distributes prey across the four nest exits and handles wandering and fleeing. `BP_MazePrey` selects from the three spirit variants under `Content/Maze/Prey/`.
