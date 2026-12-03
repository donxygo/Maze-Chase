# Maze_Chase — 团队开发与协作指南

> [English](./README.md) | [中文](./README.zh-CN.md)
>
> **Unreal Engine 5.8.4 · 纯蓝图项目 · 2.5D 固定正交斜俯视视角**
>
> 本文档面向全体开发成员，覆盖**核心玩法、环境上手、架构总览、4 线并行分工、各线接入指引与 Git 防冲突铁律**。
> 如需查阅逐个蓝图函数的精确参数签名、事件注册表与模块历史验收记录，请查看底层技术文档：[Maze_Chase_Architecture.zh-CN.md](./Maze_Chase_Architecture.zh-CN.md)（英文版：[Maze_Chase_Architecture.md](./Maze_Chase_Architecture.md)）。

---

## 1. 项目概览与核心玩法

**Maze_Chase** 是一款快节奏俯视角迷宫对抗游戏，采用 **“4 人轮式逃杀 + 刷逃跑野怪发育”双驱动玩法**：

- **轮式追猎闭环（1 玩家 + 3 AI）**：开局 4 人组成首尾相连的追猎环 `1 → 2 → 3 → 4 → 1`。你只能淘汰你的当前猎物，同时必须防备追你的猎人；有人出局后闭环自动重连，直至 2 人互追决出最后 **1 名唯一胜者**。玩家提前出局后保留全图固定视角观战，终局可一键重开。
- **逃跑野怪发育机制**：关卡中央红框巢穴会分批放出永不攻击、受惊沿走廊逃跑的野怪（场上维持 8 只，死后错峰补刷）。通过同一套左键主动攻击击杀野怪获取递增经验（`[0, 1, 3, 6, 10]` → `Lv.1 ~ Lv.5`），提升成长倍率 `GrowthScale`（`1.00 ~ 1.60`），强化攻击/技能范围。

```mermaid
flowchart LR
    subgraph Ring["驱动一：4 人轮式追猎闭环"]
        P1["1 号位：玩家 (亮白金)"] --> P2["2 号位：Blinky 直追 (正红)"]
        P2 --> P3["3 号位：Pinky 预判 (亮粉)"]
        P3 --> P4["4 号位：Clyde 游走 (亮紫)"]
        P4 --> P1
        P1 -. "合法击杀" .-> Reconnect["被淘汰者隐藏禁碰 / 闭环自动重连"]
        Reconnect --> Duel["存活 2 人互追决胜 -> 唯一胜者"]
    end

    subgraph Farm["驱动二：逃跑野怪发育"]
        Nest["中央红框巢穴 (Arena_ChaserSpawn)"] --> Prey["8 只逃跑野怪 (受惊加速逃离 / 永不攻击)"]
        Prey --> Kill["左键统一攻击 1 击必杀"]
        Kill --> XP["递增经验 Lv.1 ~ Lv.5 (阈值 0/1/3/6/10)"]
        XP --> Scale["GrowthScale 1.00 ~ 1.60 强化攻击与未来角色技能"]
        Kill -. "冷却错峰补刷" .-> Nest
    end

    Scale -. "发育反哺对抗" .-> P1
```

### 当前已封板基线（`main` 分支开箱可玩）

| 操作 / 画面元素 | 说明 |
|---|---|
| `WASD` | 基础移动（`420 cm/s`） |
| `Left Shift`（按住） | 加速冲刺（`700 cm/s`，松开恢复） |
| `Space` | 跳跃（可跨过 2 处 **橙色 80 cm 矮墙** 捷径） |
| `Left Ctrl`（按住） | 下蹲（`180 cm/s`，可钻过 2 处 **绿色 140 cm 横梁** 捷径） |
| `鼠标左键` | 主动攻击（带 `1.0 s` 冷却、防穿高墙校验；同时传出光标地面落点供未来技能使用） |
| `R` 键 / 结算按钮 | 终局重开本局 |
| 场上脚下双色光圈 | **亮绿内圈** = 你要追杀的猎物；**警示红圈** = 正在追你的猎人（2 人互追时叠成同心双环） |
| 屏幕顶部 HUD | 实时存活追猎环顺序条 + 当前 `LV.X / EXP` 发育进度 + 观战/终局提示 |

> 当前 `main` 分支已完成全部 6 个核心玩法模块与 2 处扩展预留口（0 Error / 0 Warning）。**4 角色 3D 模型与差异化技能、AI 进阶策略与野怪美术、场景风格化美术、正式 UI 与音画特效**即为后续 4 条并行线的开发重点。

---

## 2. 环境准备与首次运行（5 分钟上手）

### 硬性环境要求
1. **引擎版本统一**：**Unreal Engine 5.8.4**（严禁使用其他版本保存覆盖 `.uasset` / `.umap`）。
2. **必须安装 Git LFS**：项目所有 `.uasset`、`.umap`、3D 模型、贴图与音视频均由 `.gitattributes` 交给 Git LFS 管理。

### 首次克隆与运行步骤
```powershell
# 1. 首次使用本机 Git 时初始化一次 LFS（务必在 clone 之前执行！）
git lfs install

# 2. 克隆仓库
git clone <仓库URL>
cd Maze_Chase

# 3. 确认 LFS 资产拉取完整（如怀疑未拉取成功可手动补拉）
git lfs pull
```

4. 双击打开 `Maze_Chase.uproject`，在内容浏览器打开 `Content/Maze/Maps/L_Maze`。
5. 点击工具栏 **Play（PIE）**，确认：
   - 鼠标光标正常可见，WASD / Shift / Space / Ctrl / 左键攻击均可正常响应；
   - 3 名 AI 正常沿走廊移动追逃，中央红框陆续跑出薄荷绿逃跑野怪；
   - 击杀野怪顶部 `LV / EXP` 正常增长，淘汰全部对手后弹出终局卡片且可按 `R` 重开。

> **踩坑排查**：若打开工程后蓝图全部丢失或报错，99% 是克隆前未运行 `git lfs install` 导致 `.uasset` 仅为 1KB 文本指针；执行 `git lfs install && git lfs pull` 后重新打开编辑器即可。

---

## 3. 核心架构与工程目录

### 3.1 运行时组件黑盒装配架构

全项目严格遵循 **“Actor Component 黑盒接口 + Event Dispatcher，零跨模块 `Cast To`”** 原则：

```mermaid
flowchart TD
    subgraph GM["BP_MazeGameMode (全局调度宿主)"]
        RM["BPC_RingMatchManager - 4槽生成 / 轮式闭环 / 权威淘汰"]
        PM["BPC_PreyManager - 中央红框巢穴 / 8只野怪错峰补刷"]
    end

    subgraph CHAR["BP_MazeCharacter (玩家 & AI 共用基类)"]
        CP["BPC_ChaseParticipant - 身份编号 / 存活态 / 猎物与猎人"]
        UA["BPC_UnifiedAttack - RequestAttackAtLocation 攻击路由"]
        GP["BPC_GrowthProgress - 递增经验 / GrowthScale 倍率"]
        SK["BPC_PrimarySkillBase 子类 (可选挂载 - 差异化技能插槽)"]
    end

    subgraph PC["BP_MazePlayerController (玩家表现)"]
        IND["BPC_ChaseTargetIndicators - 脚下绿/红追踪光圈"]
        HUD["BP_MazeHUD - 顶部环条 / 成长条 / 终局结算"]
    end

    subgraph PREY["BP_MazePrey (逃跑野怪)"]
        PT["BPC_PreyTarget - 1击必杀 / 发放经验 / OnPreyKilled"]
        PAI["BP_PreyAIController - 走廊漫游 & 受惊背向逃跑"]
    end

    AI["BP_MazeAIController (3性格 AI)"] -- "只读状态 & 发起攻击" --> CP
    AI -- "RequestAttackAtLocation" --> UA
    UA -- "若挂载自定义技能组件" --> SK
    UA -- "SubmitAttackHit" --> RM
    UA -- "TryKillByAttack" --> PT
    SK -. "读取 GrowthScale" .-> GP
    PT -- "AddExperience" --> GP
    PT -- "OnPreyKilled" --> PM
    RM -- "OnRingUpdated / OnMatchFinished" --> HUD
    RM -- "QueryAliveParticipants" --> IND
```

### 3.2 目录结构速览（自有资产集中于 `Content/Maze/`）

```text
Maze_Chase/
├── Maze_Chase.uproject
├── README.md                        # 团队开发指南（英文，GitHub 首页）
├── README.zh-CN.md                  # 团队开发指南（中文）
├── Maze_Chase_Architecture.md       # 底层接口契约表与模块实现细则（英文）
├── Maze_Chase_Architecture.zh-CN.md # 底层接口契约表与模块实现细则（中文）
├── .gitignore / .gitattributes      # UE5 忽略规则与 Git LFS 规则
├── Config/                          # DefaultEngine.ini (导航) / DefaultInput.ini (鼠标不锁定) 等
└── Content/
    ├── Characters/                  # 引擎模板原型骨骼依赖（勿删）
    ├── Input/                       # 引擎模板基础输入依赖 IA_Move / IA_Jump（勿删）
    └── Maze/                        # ★ 项目全部自有资产（封板基线 40 个资产）
        ├── Maps/                    # L_Maze.umap（主关卡）
        ├── Blueprints/              # 4 个核心 Actor + Components/ (8 个黑盒组件)
        │   └── Characters/          # [份 1 独占] 4 角色子类 & 技能组件子类
        ├── Characters/              # [份 1 独占] 角色 3D 模型 / 骨骼 / 材质 / 动画资产
        ├── AI/                      # [份 2 独占] BP_MazeAIController / BP_PreyAIController
        ├── Prey/                    # [份 2 独占] 野怪 3D 模型 / 材质 / 动画资产
        ├── Environment/             # [份 3 独占] 场景风格化 3D 模型 / 贴图 / 装饰物
        ├── Materials/               # 原型材质（场景材质归份 3；光圈材质归份 4）
        ├── UI/                      # [份 4 独占] BP_MazeHUD 及正式 UMG 界面
        ├── Audio/                   # [份 4 独占] BGM / 打击 / 击杀 / 升级 / 逃跑音效
        ├── VFX/                     # [份 4 独占] 攻击 / 技能 / 淘汰 / 升级粒子特效
        ├── Animations/              # 原型动画蓝图 ABP_MazeLocomotion 与蹲姿动画
        └── Input/                   # IMC_Maze 及 IA_Sprint / IA_Crouch / IA_Attack / IA_Restart
```

---

## 4. 4 线并行分工与接口对接地图

核心骨架已在 `main` 分支封板，后续量产与风格化内容划分为 **4 条低耦合并行工作线**，采用 **一工作线一分支、目录严格隔离** 推进：

```mermaid
flowchart LR
    CORE["main 共享骨架只读基线 - 规则 / 攻击路由 / 成长 / 4槽接口"]

    L1["份 1：角色全链路线 - feat/characters"]
    L2["份 2：AI 策略与野怪生态线 - feat/ai-prey"]
    L3["份 3：场景美术与风格化线 - feat/scene-art"]
    L4["份 4：UI 流程与视听反馈线 - feat/ui-audio"]

    CORE --> L1
    CORE --> L2
    CORE --> L3
    CORE --> L4

    L1 --> D1["Blueprints/Characters/ & Characters/"]
    L2 --> D2["AI/ & Prey/ & BP_MazePrey"]
    L3 --> D3["Environment/ & 场景Materials/ & L_Maze.umap"]
    L4 --> D4["UI/ & Audio/ & VFX/ & 光圈Materials/"]
```

### 4.1 4 线职责、分支与目录清单

| 工作线 | 分支名 | 核心交付内容 | 独占写权限目录 |
|---|---|---|---|
| **份 1：角色全链路线** | `feat/characters` | 4 名差异化角色全流程 3D 资产管线（概念 → 3D 生成/拓扑/贴图 → 骨骼绑定与动画重定向 → 引擎导入）+ 4 个差异化技能实现（如橡皮人定向伸手、犀牛砸地冲击等） | `Content/Maze/Blueprints/Characters/`<br>`Content/Maze/Characters/`<br>（可在 `Animations/` 下建角色专属子目录） |
| **份 2：AI 策略与野怪生态线** | `feat/ai-prey` | 3 名 AI 策略升级（刷野发育与追猎/逃跑智能权衡、三性格差异强化、可选捷径寻路）+ 野怪 3D 资产/动作/受惊表现与刷怪生态数值调优 | `Content/Maze/AI/`<br>`Content/Maze/Prey/`<br>`Content/Maze/Blueprints/BP_MazePrey` |
| **份 3：场景美术与风格化线** | `feat/scene-art` | `L_Maze` 整体风格化视觉升级：地面、高墙、80 cm 跳跃矮墙、140 cm 下蹲横梁与中央红框巢穴的美术模型、材质、灯光、后期氛围 | `Content/Maze/Environment/`<br>`Content/Maze/Materials/`（场景材质）<br>`Content/Maze/Maps/L_Maze.umap`（**唯一改图分支**） |
| **份 4：UI 流程与视听反馈线** | `feat/ui-audio` | 开始菜单、暂停/说明界面、正式 UMG HUD 美化、脚下指示光圈升级，以及全套 BGM / SFX 音效与攻击/击杀/升级 Niagara 特效 | `Content/Maze/UI/`<br>`Content/Maze/Audio/`<br>`Content/Maze/VFX/`<br>`Content/Maze/Materials/`（`M_TargetRing` / `MI_Ring*`） |

---

## 5. 各线“拿来即用”接入速查

无需通读全部蓝图，各线只需按以下标准接口接入即可与主干无缝联调：

### 份 1（角色全链路线）：零改基类接入新角色与技能
1. 在 `Content/Maze/Blueprints/Characters/` 右键 `BP_MazeCharacter` → **Create Child Blueprint Class**（如 `BP_MazeCharacter_Rubber`），替换骨骼模型、动画蓝图与材质。
2. 在同目录右键 `BPC_PrimarySkillBase` → **Create Child Blueprint Class**（如 `BPC_Skill_RubberArm`）：
   - Override **`ExecuteSkillAtLocation(AimWorldLocation) -> bAttackStarted`**；
   - 通过 `GetOwner() -> GetComponentByClass(BPC_GrowthProgress) -> GetGrowthState()` 读取 `OutGrowthLevel` / `OutGrowthScale` 缩放技能距离或范围；
   - 命中玩家/AI 时调用 `GetGameMode -> GetComponentByClass(BPC_RingMatchManager) -> SubmitAttackHit(GetOwner(), HitActor)`；
   - 命中野怪时调用 `HitActor -> GetComponentByClass(BPC_PreyTarget) -> TryKillByAttack(GetOwner())`。
3. 把 `BPC_Skill_RubberArm` 挂载到 `BP_MazeCharacter_Rubber` 上即可——**玩家左键地面落点**与 **AI 追近出击**会自动多态路由进你的技能，并自带阵亡观战防误触保护。
4. 角色合入 `main` 后，由主干统一填入 `BPC_RingMatchManager.ParticipantClasses[0..3]`（请勿在 `feat/characters` 分支直接修改 `BPC_RingMatchManager`）。

### 份 2（AI 策略与野怪生态线）：只读黑盒查询与统一出击
- 在 `BP_MazeAIController` 中：
  - 查自身编号/存活/猎物/猎人：`GetComponentByClass(BPC_ChaseParticipant) -> GetParticipantState()`；
  - 查全场存活者：`GetGameMode -> GetComponentByClass(BPC_RingMatchManager) -> QueryAliveParticipants()`；
  - 查自身发育等级：`GetComponentByClass(BPC_GrowthProgress) -> GetGrowthState()`；
  - 发动攻击（无论未来 AI 操控什么角色）：统一调用 `GetComponentByClass(BPC_UnifiedAttack) -> RequestAttackAtLocation(TargetLocation)`。
- 替换 `BP_MazePrey` 外观模型/动画时，保持胶囊体半径约 **`22 cm`** 与 **`Pawn` 实体 Block 碰撞**，确保既能逼入墙角又不会在 `140 cm` 走廊堵死通道。

### 份 3（场景美术与风格化线）：`L_Maze.umap` 逻辑锚点红线
美术模型替换建议采用 **“视觉网格关碰撞 + 保留简化阻挡盒”** 方案。**严禁删除、重命名或修改以下逻辑 Actor 及 Tag**：

| 关卡大纲路径 / Actor | 必须保留的配置 / Tag | 破坏后果 |
|---|---|---|
| `Maze/Gameplay/SpawnPoints/Maze_Spawn_01` ~ `04` | Tag：`MazeSpawn` + `Spawn_1` ~ `Spawn_4` | 开局 4 人无法定位，全部叠在原点 |
| `Maze/Gameplay/Arena_ChaserSpawn` | 位于中央红框巢穴内，且上方开口畅通 | 野怪无法正常出笼或卡死在巢穴内 |
| `Maze/Navigation/Arena_NavMeshBounds` & `RecastNavMesh` | `AgentHeight=180` / `Radius=35` / `Dynamic` / `ForceRebuildOnLoad=True` | AI 与野怪原地不动（改图后请按 **`P` 键** 检查绿色 NavMesh 覆满普通走廊且不跨矮墙/低梁） |
| `Maze/Camera/Arena_FixedIsometricCamera` | 固定正交 55° 全图视角 | 避免高墙顶部装饰遮挡下方通道视野 |
| 障碍通行尺寸 | 2 处跳跃矮墙高 `80 cm`；2 处下蹲横梁净空 `140 cm` | 破坏玩家跳跃与下蹲捷径手感 |

### 份 4（UI 流程与视听反馈线）：零耦合事件驱动接入
- 直接在 `BP_MazeHUD`、UMG 控件或音效/特效管理器中绑定既有 **8 个 Event Dispatcher**，无需改动任何规则蓝图：
  - 赛程与淘汰（来自 `BPC_RingMatchManager`）：`OnRingUpdated`、`OnParticipantEliminated`、`OnMatchFinished`；
  - 攻击表现（来自 `BPC_UnifiedAttack`）：`OnAttackExecuted(Attacker, bDidEliminate)`；
  - 成长反馈（来自 `BPC_GrowthProgress`）：`OnExperienceGained`、`OnGrowthLevelChanged`；
  - 野怪与关系（来自 `BPC_PreyTarget` / `BPC_ChaseParticipant`）：`OnPreyKilled`、`OnRelationChanged`。
- 重开按钮直接调用 `BPC_RingMatchManager::RequestRestartMatch()`。

---

## 6. Git 分支协作与防二进制冲突铁律

UE5 的 `.uasset` / `.umap` 是二进制文件，**两人同时修改同一文件无法文本合并，冲突时只能整文件丢弃一方**。全员务必遵守以下协作流：

```mermaid
flowchart LR
    M0["main (封板基线)"] --> B1["feat/characters (独占目录)"]
    M0 --> B2["feat/ai-prey (独占目录)"]
    M0 --> B3["feat/scene-art (独占 L_Maze)"]
    M0 --> B4["feat/ui-audio (独占目录)"]

    B1 --> CHK["关UE -> 拉取最新main -> 3项自检"]
    B2 --> CHK
    B3 --> CHK
    B4 --> CHK

    CHK --> PR["每 2~3 天小步 PR 合入 main"]
    PR --> M1["main (集成新基线 -> 通知全员同步)"]
```

### 三条绝对红线
1. **共享骨架只读红线**：以下核心文件在各功能分支均为只读，**禁止顺手修改提交**（确需扩展时先在群里说明，在 `main` 统一改完后再全员同步）：
   - `BP_MazeGameMode`、`BP_MazeCharacter`（基类）、`BP_MazePlayerController`、`BPC_RingMatchManager`、`BPC_ChaseParticipant`、`BPC_UnifiedAttack`、`BPC_PrimarySkillBase`、`BPC_GrowthProgress`、`BPC_PreyManager`、`BPC_PreyTarget`、`IMC_Maze`、`IA_*`、`Config/*.ini`、`Maze_Chase.uproject`。
2. **`L_Maze.umap` 独占红线**：除 `feat/scene-art` 分支外，其他分支在编辑器中试玩后若弹出保存 `L_Maze` 提示，**一律取消勾选、不要保存提交**。
3. **切分支前先关 UE 编辑器**：切分支、执行 `git pull` 或 `git merge` 前务必先关闭 Unreal Editor，避免文件被进程占用锁死或缓存错乱。

### 日常命令与 PR 合前自检 3 件套
```powershell
# 首次创建自己的工作分支（以 feat/characters 为例）
git checkout main
git pull origin main
git checkout -b feat/characters

# 开发期间定期同步主干进度（先关 UE 编辑器！）
git fetch origin
git merge origin/main

# 提交推送前检查有没有误改共享只读文件
git status
```

**每次提交 PR 合入 `main` 前自检（每 2–3 天小步合入一次，切忌憋到最后一天大合并）**：
- [ ] `git status` 中**只包含本工作线独占目录**下的资产，无误改共享基类或 `L_Maze.umap`（份 3 除外）；
- [ ] 修改过的所有蓝图在 UE 5.8 中编译均为 **0 Error / 0 Warning**；
- [ ] 打开 `L_Maze` 点击 Play 完整试玩一局，确认追猎、野怪发育与重开流程正常。

---

## 7. 资产命名与仓库整洁规范

| 资产类型 | 前缀 | 示例 |
|---|---|---|
| 普通蓝图 / 角色子类 | `BP_` | `BP_MazeCharacter_Rubber` |
| Actor Component 组件 | `BPC_` | `BPC_Skill_RubberArm` |
| Widget 界面蓝图 | `WBP_` | `WBP_MainMenu`、`WBP_GameHUD` |
| 材质 / 材质实例 | `M_` / `MI_` | `M_WallStylized`、`MI_RhinoBody` |
| 骨骼网格 / 静态网格 | `SK_` / `SM_` | `SK_RubberMan`、`SM_MazePillar` |
| 动画蓝图 / 动画序列 | `ABP_` / `A_` | `ABP_Rhino`、`A_RhinoSlam` |
| 粒子特效 / 音效 | `NS_` / `SFX_` / `BGM_` | `NS_SlamShockwave`、`SFX_PreyKill` |

- **全英文、无空格、无中文路径**：UE5 资产与文件夹命名严禁包含中文字符或空格，防止跨机引用损坏或打包失败。
- **按需导入、拒绝整包垃圾**：外部 3D 生成资产（如 FBX/GLB）或商城素材包先在本地整理筛选，只将实际用到的模型、贴图与动画导入对应工作目录；不要把临时截图、测试关卡或 `.py` 脚本提交到仓库。

---

## 8. 冥界场景美术（份 3）

当前可试玩的 `L_Maze` 美术版本为砂岩冥河王座厅。检出场景美术变更后，运行 `git lfs pull` 下载地图及资产。使用 **UE 5.8.4** 打开 `/Game/Maze/Maps/L_Maze`，等待导航生成完成后，通过 **Play in Editor** 试玩。

- **关卡大纲**：新增 `Maze/StylizedEnvironment/`，与既有 `Camera`、`Gameplay`、`Geometry`、`Lighting`、`Navigation` 并列。内部按 `Architecture`（石墙与压顶）、`Floor`、`FloorDetails`、`Altar`、`Traversal`（跳跃/下蹲）、`Perimeter`、`Props`、`Lighting`、`Atmosphere` 分类。
- **内容浏览器**：新增 `Content/Maze/Environment/Underworld/`，分为 `Meshes`、`Materials`、`Textures`、`Blueprints`。`BP_UnderworldInstances` 仅用于归组显示模型实例，没有玩法逻辑。
- **可编辑贴图源文件**：`SourceArt/Environment/Underworld/T_UnderworldStone.png`，对应导入后的 `T_UnderworldStone`。
- **碰撞归属**：原有几何仍保留在 `Maze/Geometry/`，仅关闭模型显示，继续承担原本的碰撞。全部新增装饰模型均为 **No Collision**，且 **Can Ever Affect Navigation = false**。后续移动墙体时，需要同步移动原碰撞几何与对应的美术实例。
- **编辑归组实例**：选择 `UW_*` Actor，再选择其 `VisualInstances` 组件，可调整实例变换与材质覆盖。材质实例用于调整石材颜色、粗糙度、金属感和微光；`MI_UW_SoulFlame`、`MI_UW_FlameCore` 使用缓慢明暗变化的自发光材质。

第二轮美术采用更大的石板、破损墙石和浮雕，将暖色照明集中在召唤祭坛，并补上深渊一侧的分层地基。68 组模型与 8 盏灯光继续按关卡大纲分类管理。原有 201 个 Actor 的变换、Tag、文件夹、模型和碰撞配置保持不变，两个原型出生点文字标签隐藏。既有 `Arena_Sun`、`Arena_Ambient` 的光色/强度按美术效果调整。

细节补充加入暗红祭器、祭坛前的铜色地砖镶边、两处通道镶边，以及前侧外墙下方的阶梯式支墩。可在关卡大纲的 `Maze/StylizedEnvironment/SetDressing/` 中编辑这四类装饰。

早期的水仙花平原方案使用炭黑玄武岩、灰褐石板、铜饰和流动熔岩。相关美术保留在关卡内，当前已隐藏。关卡大纲的 `Maze/StylizedEnvironment/Asphodel/` 包含熔岩湖、前侧岩岸和游戏镜头中的左右岩岸。两侧各有三座岩台，配有碎石、断柱和供器，四座新火盆分布在岩台上。共用材质位于 `Content/Maze/Environment/Asphodel/Materials/`。

当前的冥河王座厅风格使用砂岩、青绿墙裙、青铜镶边和火盆。迷宫由下沉的炭灰色地基、后方低矮的岩壁，以及两侧火盆石台旁的碎石收边。建筑装饰、地砖镶边、祭坛和边缘道具位于 `Maze/StylizedEnvironment/ThroneRoom/`。`ArchitecturalDetails/` 收纳前墙石饰、四个区域地标、祭坛浮雕和地面镶边。`Finishing/` 收纳四区铺地、两侧建筑残迹、磨损装饰和暖色补光。第三方资产署名见架构文档第 5.6 节。

当前王座厅版本已保存并重新载入关卡。四组相邻出生点之间的普通走廊寻路全部通过。14 秒的 PIE 采样中，三名 AI 均有移动，没有出现导航 building/locked 状态。此前发现的 AI 淘汰切换 `Accessed None` 属于另一项玩法问题，尚未修改。尚未验证独立打包版本。详细记录见架构文档第 5.6 节。
