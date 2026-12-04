# Maze_Chase — Team Development & Collaboration Guide

> [English](./README.md) | [中文](./README.zh-CN.md)
>
> **Unreal Engine 5.8.4 · Pure Blueprint Project · 2.5D Fixed Orthographic Isometric View**
>
> This guide is for all team members and covers **core gameplay, setup, architecture overview, 4-lane parallel division, plug-and-play integration guides, and Git anti-conflict rules**.
> For exact Blueprint function signatures, Event Dispatcher registries, and module verification logs, see [Maze_Chase_Architecture.md](./Maze_Chase_Architecture.md).

---

## 1. Project Overview & Core Gameplay

**Maze_Chase** is a fast-paced top-down maze arena game built around a **Dual-Drive Core Loop**:

- **Drive 1 — 4-Player Cyclic Chase Elimination (1 Player + 3 AI)**: At match start, all 4 participants form a closed chase ring (`1 → 2 → 3 → 4 → 1`). You can only eliminate your assigned target while evading your assigned hunter. When someone is eliminated, the ring automatically reconnects until the final 2 enter a mutual duel to crown **1 sole winner**. If the player is eliminated early, the fixed full-map camera stays active for spectating, with instant match restart at match end.
- **Drive 2 — Fleeing Prey Farming & Growth**: Passive, non-attacking prey monsters stream staggered out of the Center Red Pen (`Arena_ChaserSpawn`), maintaining 8 active preys across the corridors and respawning staggered after death. Players and AI use the same primary attack to 1-hit kill fleeing preys, gaining XP along an escalating curve (`[0, 1, 3, 6, 10]` → `Lv.1 ~ Lv.5`) that raises `GrowthScale` (`1.00 ~ 1.60`) to scale attack/skill reach.

```mermaid
flowchart LR
    subgraph Ring["Drive 1: 4-Player Cyclic Chase Ring"]
        P1["Slot 1: Player (Gold-White)"] --> P2["Slot 2: Blinky Chaser (Red)"]
        P2 --> P3["Slot 3: Pinky Ambush (Pink)"]
        P3 --> P4["Slot 4: Clyde Scatter (Purple)"]
        P4 --> P1
        P1 -. "Valid Kill" .-> Reconnect["Eliminated Hidden & Disabled / Ring Reconnects"]
        Reconnect --> Duel["Final 2 Mutual Duel -> 1 Sole Winner"]
    end

    subgraph Farm["Drive 2: Fleeing Prey Farming & Growth"]
        Nest["Center Red Pen (Arena_ChaserSpawn)"] --> Prey["8 Fleeing Preys (Flee on Sight / Never Attack)"]
        Prey --> Kill["LMB Unified Attack (1-Hit Kill)"]
        Kill --> XP["Escalating XP Lv.1 ~ Lv.5 (0/1/3/6/10)"]
        XP --> Scale["GrowthScale 1.00 ~ 1.60 Scales Attack & Skills"]
        Kill -. "Staggered Respawn" .-> Nest
    end

    Scale -. "Growth Empowers Combat" .-> P1
```

### Frozen Playable Baseline (`main` Branch)

| Input / Visual Cue | Description |
|---|---|
| `WASD` | Base movement (`420 cm/s`) |
| `Left Shift` (Hold) | Sprint (`700 cm/s`, returns to base speed on release) |
| `Space` | Jump (clears the 2 **orange 80 cm jump hurdles**) |
| `Left Ctrl` (Hold) | Crouch (`180 cm/s`, passes under the 2 **green 140 cm crouch beams**) |
| `Left Mouse Button` | Primary attack (`1.0 s` cooldown, wall-LOS check; also passes cursor ground-hit world location to custom skills) |
| `R` / Restart Button | Restart match on match end |
| Ground Target Rings | **Bright Green inner ring** = your target; **Alert Red outer ring** = your hunter (concentric during 2-player duel) |
| Top HUD Bar | Live cyclic chase ring order, `LV.X / EXP` growth progress, spectate banner, and end-of-match winner card |

> All 6 core gameplay modules and 2 pre-reserved extension hooks are frozen on `main` (0 Errors / 0 Warnings). **4-character 3D assets & differentiated skills, advanced AI & prey ecology, stylized environment art, and polished UI/audio/VFX** are the focus of the 4 parallel lanes below.

---

## 2. Environment Setup & First Run (5-Minute Quickstart)

### Requirements
1. **Engine Version**: **Unreal Engine 5.8.4** (strictly identical across all teammates — do **not** save assets with another UE version).
2. **Git LFS Installed**: All `.uasset`, `.umap`, 3D models, textures, and audio/video files are tracked via Git LFS in `.gitattributes`.

### Clone & Verify Playable Loop
```powershell
# 1. Initialize Git LFS once on your machine (MUST run before cloning!)
git lfs install

# 2. Clone the repository
git clone <REPO_URL>
cd Maze_Chase

# 3. Verify LFS binary assets are downloaded
git lfs pull
```

4. Open `Maze_Chase.uproject` in UE 5.8.4 and open `Content/Maze/Maps/L_Maze`.
5. Click **Play (PIE)** and verify:
   - Mouse cursor is visible; WASD / Shift / Space / Ctrl / LMB attack all respond cleanly;
   - All 3 AI move along corridors chasing/evading, and mint-green fleeing preys emerge from the Center Red Pen;
   - Killing preys increments `LV / EXP`, and eliminating all opponents shows the winner overlay with `R` / click restart.

> **Troubleshooting**: If Blueprints appear missing or corrupt after cloning, Git LFS pointers (`~1 KB`) were checked out instead of binary files. Close UE Editor, run `git lfs install && git lfs pull`, and reopen the project.

---

## 3. Core Architecture & Project Structure

### 3.1 Runtime Component Black-Box Architecture

The entire project enforces **Actor Component Black-Box Contracts + Event Dispatchers with zero cross-module `Cast To`**:

```mermaid
flowchart TD
    subgraph GM["BP_MazeGameMode (Match Host)"]
        RM["BPC_RingMatchManager - 4-Slot Spawn / Ring Loop / Authoritative Kill"]
        PM["BPC_PreyManager - Center Red Pen / 8-Prey Staggered Respawn"]
    end

    subgraph CHAR["BP_MazeCharacter (Player & AI Base Class)"]
        CP["BPC_ChaseParticipant - ID / Alive State / Target & Hunter Cache"]
        UA["BPC_UnifiedAttack - RequestAttackAtLocation Router"]
        GP["BPC_GrowthProgress - Escalating XP / GrowthScale"]
        SK["BPC_PrimarySkillBase Child (Optional Plug-in Skill Slot)"]
    end

    subgraph PC["BP_MazePlayerController (Player Feedback)"]
        IND["BPC_ChaseTargetIndicators - Green Target & Red Hunter Rings"]
        HUD["BP_MazeHUD - Top Ring Bar / Growth Badge / End Screen"]
    end

    subgraph PREY["BP_MazePrey (Fleeing Prey)"]
        PT["BPC_PreyTarget - 1-Hit Kill / Grant XP / OnPreyKilled"]
        PAI["BP_PreyAIController - Corridor Wander & Flee"]
    end

    AI["BP_MazeAIController (3-Personality AI)"] -- "Read State" --> CP
    AI -- "RequestAttackAtLocation" --> UA
    UA -- "If Skill Component Mounted" --> SK
    UA -- "SubmitAttackHit" --> RM
    UA -- "TryKillByAttack" --> PT
    SK -. "Read GrowthScale" .-> GP
    PT -- "AddExperience" --> GP
    PT -- "OnPreyKilled" --> PM
    RM -- "OnRingUpdated / OnMatchFinished" --> HUD
    RM -- "QueryAliveParticipants" --> IND
```

### 3.2 Directory Layout (All Project Assets Under `Content/Maze/`)

```text
Maze_Chase/
├── Maze_Chase.uproject
├── README.md                        # Team guide (English, GitHub landing page)
├── README.zh-CN.md                  # Team guide (Chinese)
├── Maze_Chase_Architecture.md       # Detailed contract tables & module build logs (English)
├── Maze_Chase_Architecture.zh-CN.md # Detailed contract tables & module build logs (Chinese)
├── .gitignore / .gitattributes      # UE5 ignore rules & Git LFS rules
├── Config/                          # DefaultEngine.ini (NavMesh), DefaultInput.ini (cursor), etc.
└── Content/
    ├── Characters/                  # Engine Third-Person template mannequin dependency (do not delete)
    ├── Input/                       # Engine template IA_Move / IA_Jump dependency (do not delete)
    └── Maze/                        # ★ All project-owned assets (40 frozen baseline assets)
        ├── Maps/                    # L_Maze.umap (Main arena level)
        ├── Blueprints/              # 4 core Actors + Components/ (8 black-box components)
        │   └── Characters/          # [Lane 1 Exclusive] 4 character subclasses & skill components
        ├── Characters/              # [Lane 1 Exclusive] Character 3D meshes / rigs / materials / anims
        ├── AI/                      # [Lane 2 Exclusive] BP_MazeAIController & BP_PreyAIController
        ├── Prey/                    # [Lane 2 Exclusive] Prey 3D meshes / materials / anims
        ├── Environment/             # [Lane 3 Exclusive] Stylized arena meshes / props / textures
        ├── Materials/               # Prototype materials (scene mats -> Lane 3; ring mats -> Lane 4)
        ├── UI/                      # [Lane 4 Exclusive] BP_MazeHUD & production UMG widgets
        ├── Audio/                   # [Lane 4 Exclusive] BGM & SFX (attack, kill, level-up, flee)
        ├── VFX/                     # [Lane 4 Exclusive] Niagara effects (attack, skill, elimination, level-up)
        ├── Animations/              # Prototype ABP_MazeLocomotion & crouch animations
        └── Input/                   # IMC_Maze & IA_Sprint / IA_Crouch / IA_Attack / IA_Restart
```

---

## 4. 4-Lane Parallel Division & Ownership Map

With the core gameplay skeleton frozen on `main`, production work splits cleanly into **4 independent parallel lanes**, each working on its own feature branch with strict directory isolation:

```mermaid
flowchart LR
    CORE["main Frozen Shared Core - Rules / Attack Router / Growth / 4-Slot Spawner"]

    L1["Lane 1: Characters & Skills - feat/characters"]
    L2["Lane 2: AI Strategy & Prey Ecology - feat/ai-prey"]
    L3["Lane 3: Environment Art & Stylization - feat/scene-art"]
    L4["Lane 4: UI Flow & Audio-Visual Feedback - feat/ui-audio"]

    CORE --> L1
    CORE --> L2
    CORE --> L3
    CORE --> L4

    L1 --> D1["Blueprints/Characters/ & Characters/"]
    L2 --> D2["AI/ & Prey/ & BP_MazePrey"]
    L3 --> D3["Environment/ & Scene Materials/ & L_Maze.umap"]
    L4 --> D4["UI/ & Audio/ & VFX/ & Ring Materials/"]
```

### 4.1 Lane Responsibilities, Branches & Exclusive Directories

| Lane | Branch Name | Core Deliverables | Exclusive Writable Directories |
|---|---|---|---|
| **Lane 1: Characters & Differentiated Skills** | `feat/characters` | Full 3D character asset pipeline for 4 characters (concept → 3D generation/topology/PBR → rigging & retargeting → UE5 import) + 4 differentiated skills (e.g. stretchy arm toward cursor, rhino ground-slam AOE) | `Content/Maze/Blueprints/Characters/`<br>`Content/Maze/Characters/`<br>*(optional per-character subfolders under `Animations/`)* |
| **Lane 2: AI Strategy & Prey Ecology** | `feat/ai-prey` | Smarter AI decision-making (balancing prey farming vs. chase/evade, stronger 3-personality contrast, optional shortcut navigation) + fleeing prey 3D assets/animations/reactions & spawning balance | `Content/Maze/AI/`<br>`Content/Maze/Prey/`<br>`Content/Maze/Blueprints/BP_MazePrey` |
| **Lane 3: Environment Art & Stylization** | `feat/scene-art` | Full visual upgrade of `L_Maze`: stylized floor, high walls, 80 cm jump hurdles, 140 cm crouch beams, Center Red Pen nest, lighting, and post-process atmosphere | `Content/Maze/Environment/`<br>`Content/Maze/Materials/` *(scene materials)*<br>`Content/Maze/Maps/L_Maze.umap` *(**ONLY branch allowed to save the map**)* |
| **Lane 4: UI Flow & Audio-Visual Feedback** | `feat/ui-audio` | Start menu, pause/controls overlay, polished UMG HUD, upgraded target/hunter ground rings, plus full BGM/SFX and Niagara VFX for attacks, kills, and level-ups | `Content/Maze/UI/`<br>`Content/Maze/Audio/`<br>`Content/Maze/VFX/`<br>`Content/Maze/Materials/` *(`M_TargetRing` / `MI_Ring*`)* |

---

## 5. Plug-and-Play Integration Guides (Per Lane)

Each lane can plug directly into the frozen core without editing shared base Blueprints:

### Lane 1 (Characters & Skills): Zero-Base-Edit Character & Skill Hook
1. Under `Content/Maze/Blueprints/Characters/`, right-click `BP_MazeCharacter` → **Create Child Blueprint Class** (e.g. `BP_MazeCharacter_Rubber`), and assign its custom Skeletal Mesh, AnimBP, and Materials.
2. Right-click `BPC_PrimarySkillBase` → **Create Child Blueprint Class** (e.g. `BPC_Skill_RubberArm`):
   - Override **`ExecuteSkillAtLocation(AimWorldLocation) -> bAttackStarted`**;
   - Read growth stats via `GetOwner() -> GetComponentByClass(BPC_GrowthProgress) -> GetGrowthState()` (`OutGrowthLevel`, `OutGrowthScale`) to scale skill range or radius;
   - On hitting a participant, call `GetGameMode -> GetComponentByClass(BPC_RingMatchManager) -> SubmitAttackHit(GetOwner(), HitActor)`;
   - On hitting a prey, call `HitActor -> GetComponentByClass(BPC_PreyTarget) -> TryKillByAttack(GetOwner())`.
3. Add `BPC_Skill_RubberArm` as a component on `BP_MazeCharacter_Rubber`. Both **Player LMB cursor ground clicks** and **AI attacks** automatically route into `ExecuteSkillAtLocation` with built-in spectate-death protection.
4. Once merged to `main`, the 4 character subclasses are assigned into `BPC_RingMatchManager.ParticipantClasses[0..3]` centrally on `main` (do **not** edit `BPC_RingMatchManager` on `feat/characters`).

### Lane 2 (AI Strategy & Prey Ecology): Read-Only Queries & Unified Attack
- Inside `BP_MazeAIController`:
  - Read own ID, alive state, target, and hunter: `GetComponentByClass(BPC_ChaseParticipant) -> GetParticipantState()`;
  - Read all alive participants: `GetGameMode -> GetComponentByClass(BPC_RingMatchManager) -> QueryAliveParticipants()`;
  - Read own growth level/scale: `GetComponentByClass(BPC_GrowthProgress) -> GetGrowthState()`;
  - Trigger attack (works seamlessly for any future character subclass): `GetComponentByClass(BPC_UnifiedAttack) -> RequestAttackAtLocation(TargetLocation)`.
- When replacing `BP_MazePrey` visuals/animations, keep the capsule radius around **`22 cm`** with solid **`Pawn` Block** collision so preys can be cornered without clogging `140 cm` corridors.

#### Implemented on `feat/ai-prey`

- `BP_MazePrey` cycles through three spirit meshes on release. `BP_PreyAIController` spreads prey across the four nest exits, keeps reachable wandering goals, and tries to continue in the same direction after arrival. A nearby participant interrupts wandering and triggers fleeing. The existing prey manager still handles releases and respawns.
- `BP_MazeAIController` rotates Blinky, Pinky, and Clyde across the AI slots between matches. Opponents weigh pellet detours and nearby prey against pursuit, with evasion taking priority. Early pellet route choices favor comparable routes that avoid another opponent's planned corridor.
- In `L_Maze`, opponents can use both crouch gates and both golden jump hurdles for assigned-target pursuit or evasion. They consider shortcuts when these offer a meaningful pursuit saving or a safer escape. Pellet collection and prey hunting use regular corridors.

### Lane 3 (Environment Art): `L_Maze.umap` Protected Logical Anchors
Decouple visuals from collision (**disable complex collision on decorative meshes and keep clean blocking volumes**). **NEVER delete, rename, or alter the Tags of these logical Actors**:

| Outliner Path / Actor | Required Tag / Setting | What Breaks If Modified |
|---|---|---|
| `Maze/Gameplay/SpawnPoints/Maze_Spawn_01` ~ `04` | Tags: `MazeSpawn` + `Spawn_1` ~ `Spawn_4` | Match manager cannot place the 4 participants at spawn pockets |
| `Maze/Gameplay/Arena_ChaserSpawn` | Keep centered in the Red Pen with top exit unobstructed | Preys fail to spawn or get stuck inside the nest |
| `Maze/Navigation/Arena_NavMeshBounds` & `RecastNavMesh` | `AgentHeight=180` / `Radius=35` / `Dynamic` / `ForceRebuildOnLoad=True` | AI and preys stop moving (press **`P`** after editing to verify green NavMesh covers all regular corridors without crossing hurdles/beams) |
| `Maze/Camera/Arena_FixedIsometricCamera` | Fixed 55° ortho full-arena view | Tall wall ornaments must not occlude corridors or character readability |
| Shortcut Clearance | 2 Jump Hurdles = `80 cm` tall; 2 Crouch Beams = `140 cm` clearance | Breaks player jump/crouch shortcut traversal |

### Lane 4 (UI & Audio-Visual Feedback): Event-Driven Zero-Coupling Hook
- Bind directly to the **8 existing Event Dispatchers** from `BP_MazeHUD`, UMG widgets, or an audio/VFX listener without editing gameplay logic:
  - Match & elimination (`BPC_RingMatchManager`): `OnRingUpdated`, `OnParticipantEliminated`, `OnMatchFinished`;
  - Combat feedback (`BPC_UnifiedAttack`): `OnAttackExecuted(Attacker, bDidEliminate)`;
  - Growth feedback (`BPC_GrowthProgress`): `OnExperienceGained`, `OnGrowthLevelChanged`;
  - Prey & target ring (`BPC_PreyTarget` / `BPC_ChaseParticipant`): `OnPreyKilled`, `OnRelationChanged`.
- Wire UI restart buttons directly to `BPC_RingMatchManager::RequestRestartMatch()`.

---

## 6. Git Branching & Binary Anti-Conflict Rules

UE5 `.uasset` and `.umap` files are **binary** — Git cannot text-merge two edits to the same asset (one side must be discarded). Follow this workflow strictly:

```mermaid
flowchart LR
    M0["main (Frozen Baseline)"] --> B1["feat/characters (Isolated Dir)"]
    M0 --> B2["feat/ai-prey (Isolated Dir)"]
    M0 --> B3["feat/scene-art (Owns L_Maze)"]
    M0 --> B4["feat/ui-audio (Isolated Dir)"]

    B1 --> CHK["Close UE -> Pull main -> 3-Item Check"]
    B2 --> CHK
    B3 --> CHK
    B4 --> CHK

    CHK --> PR["Small PR to main Every 2~3 Days"]
    PR --> M1["main (Updated Baseline -> Team Sync)"]
```

### Three Hard Red Lines
1. **Shared Core Is Read-Only on Feature Branches**: Never commit accidental edits to:
   - `BP_MazeGameMode`, `BP_MazeCharacter` (base), `BP_MazePlayerController`, `BPC_RingMatchManager`, `BPC_ChaseParticipant`, `BPC_UnifiedAttack`, `BPC_PrimarySkillBase`, `BPC_GrowthProgress`, `BPC_PreyManager`, `BPC_PreyTarget`, `IMC_Maze`, `IA_*`, `Config/*.ini`, `Maze_Chase.uproject`.
   - If a shared contract genuinely needs an extension, announce it in team chat, update it cleanly on `main`, and have everyone pull.
2. **`L_Maze.umap` Exclusive Ownership**: Only `feat/scene-art` may save and commit `L_Maze.umap`. On all other branches, **uncheck `L_Maze` if UE prompts to save on exit**.
3. **Close UE Editor Before Any Git Operation**: Always close Unreal Editor before `git checkout`, `git pull`, or `git merge` to avoid locked `.uasset` files or stale AssetRegistry caches.

### Daily Git Commands & Pre-PR Checklist
```powershell
# Create your lane branch from main (example: feat/characters)
git checkout main
git pull origin main
git checkout -b feat/characters

# Sync latest main periodically (CLOSE UE Editor first!)
git fetch origin
git merge origin/main

# Always inspect modified files before committing
git status
```

**Before opening a PR to `main` (aim for small merges every 2–3 days — avoid giant end-of-project merges)**:
- [ ] `git status` touches **only** your lane's exclusive directories (no stray edits to shared base Blueprints or `L_Maze.umap` outside Lane 3);
- [ ] Every modified Blueprint compiles with **0 Errors / 0 Warnings** in UE 5.8.4;
- [ ] Playtesting 1 full match in `L_Maze` (PIE) confirms chase elimination, prey growth, and restart all work cleanly.

---

## 7. Asset Naming & Repository Hygiene

| Asset Type | Prefix | Example |
|---|---|---|
| Actor / Character Blueprint | `BP_` | `BP_MazeCharacter_Rubber` |
| Actor Component Blueprint | `BPC_` | `BPC_Skill_RubberArm` |
| UMG Widget Blueprint | `WBP_` | `WBP_MainMenu`, `WBP_GameHUD` |
| Material / Material Instance | `M_` / `MI_` | `M_WallStylized`, `MI_RhinoBody` |
| Skeletal / Static Mesh | `SK_` / `SM_` | `SK_RubberMan`, `SM_MazePillar` |
| AnimBlueprint / AnimSequence | `ABP_` / `A_` | `ABP_Rhino`, `A_RhinoSlam` |
| Niagara VFX / Audio | `NS_` / `SFX_` / `BGM_` | `NS_SlamShockwave`, `SFX_PreyKill` |

- **ASCII English Only, No Spaces**: Never use non-ASCII characters or spaces in UE5 asset/folder names to prevent broken references or packaging failures across machines.
- **Import Only What You Use**: Curate external 3D/marketplace packs locally first; never commit raw dump packs, test maps, screenshots, or scratch scripts into the repo.

---

## 8. Underworld Environment Art (Lane 3)

The playable scene-art version of `L_Maze` is the sandstone Throne Room. After checking out the scene-art changes, run `git lfs pull` to download the map and its assets. In **UE 5.8.4**, open `/Game/Maze/Maps/L_Maze`, wait for navigation generation to finish, then use **Play in Editor**.

- **World Outliner**: `Maze/StylizedEnvironment/`, alongside the existing `Camera`, `Gameplay`, `Geometry`, `Lighting`, and `Navigation` folders. Subfolders separate `Architecture`, `Floor`, `FloorDetails`, `Altar`, `Traversal`, `Perimeter`, `Props`, `Lighting`, and `Atmosphere`.
- **Content Browser**: `Content/Maze/Environment/Underworld/` contains `Meshes`, `Materials`, `Textures`, and `Blueprints`. `BP_UnderworldInstances` is a presentation-only Actor for grouped mesh instances; it has no gameplay logic.
- **Editable texture source**: `SourceArt/Environment/Underworld/T_UnderworldStone.png` is the single source image used by `T_UnderworldStone`.
- **Collision ownership**: original geometry stays in `Maze/Geometry/`, with its mesh rendering disabled. Its collision remains active. All new decorative mesh components have **No Collision** and **Can Ever Affect Navigation = false**. When moving a wall later, update both its original collision geometry and its visual instances.
- **Editing grouped instances**: select a `UW_*` Actor, then its `VisualInstances` component. Edit the instance transforms or its material override. Material instances control stone tint, roughness, metallic response, and glow; `MI_UW_SoulFlame` and `MI_UW_FlameCore` use a pulsing emissive material.

The second art pass uses larger pavers, chipped masonry, carved friezes, an amber-lit summoning seal, and a stepped foundation. Its 68 mesh groups and 8 lights are organized in the Outliner. The original 201 Actors retain their transforms, tags, folders, meshes, and collision settings; the two prototype spawn text labels are hidden. Existing `Arena_Sun` and `Arena_Ambient` light colors/intensities are adjusted for the art pass.

The set-dressing pass adds oxblood ritual vessels, an inlaid stone apron, two passage inlays, and stepped supports under the front perimeter. Find the four groups of details under `Maze/StylizedEnvironment/SetDressing/`.

The earlier Asphodel study used charcoal basalt, ash pavers, copper accents, and an animated lava lake. Its art is retained in the map with visibility disabled. In the Outliner, `Maze/StylizedEnvironment/Asphodel/` contains the lava surface, front shoreline, and the left and right banks as seen from the game camera. Each bank has three rock shelves with rubble, ruined columns, and offerings. Four new braziers light selected shelves. The shared Asphodel materials are in `Content/Maze/Environment/Asphodel/Materials/`.

The current Throne Room pass uses sandstone, jade wall bands, bronze inlays, and braziers. A recessed charcoal foundation, low rear rock silhouettes, and rubble around the two edge torches frame the arena. Find the architecture, floor inlays, altar, and edge props under `Maze/StylizedEnvironment/ThroneRoom/`. The `ArchitecturalDetails/` folder holds the front stonework, the four quadrant landmarks, and the altar relief and inlays. The `Finishing/` folder holds four paving patches, the side ruins, surface wear, and warm accent lights. See Section 5.6 of the architecture notes for imported asset credit.

Current Throne Room verification: the map was saved and reloaded, all four ordinary-corridor routes between consecutive spawn points were valid, and all three AI moved during a 14-second PIE sample with no navigation-building lock. The previously observed AI `Accessed None` errors during elimination remain a separate gameplay issue. A standalone packaged build has not been validated. See architecture Section 5.6 for the implementation record.
