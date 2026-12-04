# Maze_Chase 核心架构文档

> [English](./Maze_Chase_Architecture.md) | [中文](./Maze_Chase_Architecture.zh-CN.md)
>
> 本文档是项目架构与模块状态的统一记录。
> 状态标记：已实现 / 开发中 / TBD。
> TBD 表示尚未确定或尚未授权开发，不代表已确认的实现方案。

## 1. 项目概述

### 1.1 基本信息

- 项目名称：Maze_Chase
- 引擎版本：Unreal Engine 5.8.4
- 工程类型：纯蓝图项目
- 表现形式：2.5D 固定正交斜俯视视角
- 开发模式：AI-Driven Architecture

### 1.2 职责与执行边界

- 项目总监负责模块规划、接口定义、资产路径和验收要求。
- UE5 蓝图执行程序员负责按任务实现节点连接、变量配置和模块逻辑。
- 不擅自添加游戏机制，不替 TBD 内容作设计决定。
- 不因目录或模块占位符存在而自动创建对应资产。
- 未授权的现有模块重构不属于新增模块任务的默认范围。

### 1.3 模块设计原则

- 保持模块高内聚、低耦合，使用黑盒方式交互。
- 跨模块交互优先使用 Blueprint Interface 和 Event Dispatcher。
- 不滥用 Cast To 建立跨模块硬引用。
- 可独立复用的功能逻辑尽量封装在 Actor Component 中。
- 接口名称、输入输出参数和事件职责须先约定，再实现。
- 不创建任务范围外的资源、脚本或报告文件。

### 1.4 当前基础

- 固定正交斜俯视相机，显示整个迷宫。
- 参考用户设计图构建的追逃灰盒地图：主场地约 33.6×23.8 m，包含地板、高墙、跳跃矮墙、下蹲横梁、出生区域和必要照明。
- 使用基础模板角色。
- WASD 移动。
- 按住左 Shift 加速，松开恢复正常速度。
- 空格起跳，受重力影响并正常落地。
- 按住左 Ctrl 下蹲，松开后在头顶空间允许时站起；包含蹲姿待机与移动动画。
- 墙体碰撞阻挡角色。

### 1.5 已确认的玩法方向与规格（核心 6 模块与封板扩展口已实现）

- 核心模式：**4人轮式逃杀模式（1 玩家 + 3 AI）**。
- 初始追猎闭环：默认开局配置为 4 人固定入位并组成闭环 `1 → 2 → 3 → 4 → 1`（预留后续随机打乱开关）：
  - **1 号位（左上象限口袋）**：玩家 — 亮白/金黄（`MI_Participant_01`）
  - **2 号位（右上象限口袋）**：AI 直追型（Blinky）— 正红（`MI_Participant_02`）
  - **3 号位（左下象限口袋）**：AI 预判截击型（Pinky）— 亮粉（`MI_Participant_03`）
  - **4 号位（右下象限口袋）**：AI 距离切换游走型（Clyde）— 亮紫（`MI_Participant_04`）
  - （选用高对比配色，避免与 `L_Maze` 青蓝高墙、橙矮墙、绿横梁混淆。）
- 统一主动攻击规则：
  - 玩家按键：**鼠标左键**（`IA_Attack`）；AI 通过同一黑盒接口 `RequestAttack` 触发。
  - 命中判定：**角色正前方近战范围**（朝向前方约 `120 cm` 处球形检测，需面向猎物出击）。
  - 节奏：**瞬发判定 + 约 `1.0 s` 冷却**（空挥有惩罚，原型期不锁移动，配合短暂视觉反馈）；仅对当前合法追猎目标生效。
- 淘汰、重连与终局流转：
  - 合法命中后，被淘汰者立即**禁用碰撞、禁用输入/AI 控制并隐藏**（不立即销毁，避免引用悬空）；原追猎者自动接管其追猎目标并重连闭环。
  - 存活降至 2 人时形成互追闭环（如 `1 ↔ 3`），凭主动攻击决出最后 **1 名唯一胜利者**。
  - 玩家提前被淘汰后，保留全图固定正交视角**继续观战**至决出唯一胜者；终局后支持按 **`R` 键或结算界面按钮**重开关卡。
- AI 驱动、数值与通行边界：
  - 驱动架构：**轻量组件 / Timer 驱动**（约 `0.15 s` 刷新追/逃双状态与目标点，调用 `NavMesh` `MoveTo`），3 个 AI 共用一套逻辑并以枚举区分 Blinky / Pinky / Clyde 目标计算策略。
  - 数值原则：**AI 与玩家同数值**（沿用 `BP_MazeCharacter` 同等基础移速 `420 cm/s` / 加速 `700 cm/s` 及同等攻击范围与冷却）。
  - 地图通行：AI 在 `L_Maze` 追猎或躲避时可以使用两处下蹲横梁和两处跳跃矮墙，吃豆和狩猎野怪时沿普通走廊寻路。详见 §5.16。
- 目标指示方案：**双层轻量提示**——屏幕顶部 HUD 显示当前存活追猎环顺序条，同时场上以脚下光圈分别标出玩家当前的“追猎目标”与“追自己的猎人”。
- **第二核心驱动（模块 6 已实现）：逃跑野怪与成长发育机制**
  - 玩法由单一猎杀升级为 **“刷逃跑野怪发育 + 轮式猎杀”双驱动模式**：因游戏核心包含主动攻击，将传统静态豆子演化为**永不攻击、会沿走廊移动并受惊逃跑的“野怪（豆怪）”**，使发育与对抗完全统一在同一套“追逐 + 走位 + 主动攻击”动词下，解决单一猎杀导致的开局迅速聚团减员问题。
  - **AI 策略**：三名对手会权衡追猎、躲避、吃豆和狩猎野怪。追猎与躲避时可以使用场内的下蹲和跳跃捷径，详见 §5.16。
  - **解耦发育骨架**：建立独立的野怪管理（`BP_MazePrey`、`BPC_PreyTarget`、`BP_PreyAIController`、`BPC_PreyManager`）与角色成长组件（`BPC_GrowthProgress`），采用**等级越高所需经验越多**的递增升级曲线（`[0, 1, 3, 6, 10]`）；现阶段将 `GrowthScale` 挂钩至统一近战攻击范围作为可验证占位效果，未来 4 角色差异化技能（如橡皮人点击目标点伸长手臂、犀牛砸地板圆形范围伤害等）可直接读取 `BPC_GrowthProgress` 零耦合接入。
- 以上核心 6 模块已全部完成 UE 5.8 蓝图构建、零错误/零警告编译与自动化验收，进入双驱动完整闭环实机试玩阶段。

### 1.6 当前待定范围

以下内容待对应模块开发或后续版本再细化，不构成提前实现的授权：

- 数值手感微调项（随模块开发在 Editor PIE 实测校准）：球形攻击检测半径、AI 警戒逃离距离与安全恢复距离、Pinky 前方预判提前量、Clyde 游走切换距离与角落点位、AI 触发加速（700 cm/s）的具体时机、野怪数量/漫游与逃跑移速/重生冷却以及递增升级阈值曲线的具体数值。
- 体力条是否引入（当前未授权）。
- 远期扩展方向：4 角色差异化技能与派生类（如橡皮人定向伸长手臂、犀牛砸地圆形范围伤害等，通过读取 `BPC_GrowthProgress` 成长倍率扩展）、开局随机顺位开关启用、障碍物动态生成、最终美术风格与动画打磨。

## 2. 核心目录结构规范

### 2.1 现有资源目录

工程自有迷宫资源位于 `Content/Maze/`：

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

说明：

- 上述蓝图、输入和材质名称在磁盘上对应 `.uasset` 文件。
- `Content/Characters/` 保留现有角色与动画依赖。
- `Content/Input/` 保留现有输入 Action 等依赖，包括 IA_Move、IA_Jump。
- 引用引擎自带资源时，不无故复制到项目中。
- 未经明确任务，不移动或重命名现有资源，避免影响引用。

### 2.2 分类约定

| 目录 | 职责 | 状态 |
|---|---|---|
| Content/Maze/Maps/ | 关卡资源 | 已存在 |
| Content/Maze/Blueprints/ | 现有角色、控制器和 GameMode 蓝图 | 已存在 |
| Content/Maze/Input/ | 迷宫专用输入动作与映射 | 已存在 |
| Content/Maze/Materials/ | 迷宫材质与材质实例 | 已存在 |
| Content/Maze/Animations/ | 项目专用动画蓝图与蹲姿动画 | 已存在 |
| Content/Maze/Blueprints/Components/ | 可复用功能组件 | 已存在 |
| Content/Maze/Blueprints/Interfaces/ | Blueprint Interface | 预留，接口明确后创建 |
| Content/Maze/Blueprints/Characters/ | 后续角色及派生类 | 预留，设计明确后创建 |
| Content/Maze/AI/ | 经确认的 AI 资源 | 已存在 |
| Content/Maze/UI/ | 经确认的 UI 与 HUD 资源 | 已存在 |

Event Dispatcher 定义在拥有该事件的蓝图或组件中，不单独创建事件资源目录。

后续新增分类、子目录及资产路径，以项目总监的具体任务约定为准。

### 2.3 命名与整洁要求

- BP_：普通蓝图。
- BPC_：Actor Component 蓝图。
- BPI_：Blueprint Interface。
- IA_：Input Action。
- IMC_：Input Mapping Context。
- WBP_：Widget Blueprint。
- L_：关卡。
- M_：材质。
- MI_：材质实例。
- Event Dispatcher 使用表达事件含义的名称，具体命名在注册表中确认。
- 临时测试节点在验收完成后删除。
- 不将测试脚本、截图、报告或备份作为正式玩法资产保留。

## 3. 模块化状态追踪

### 3.1 已实现基础模块

| 模块 | 状态 | 当前职责与资产 | 边界 |
|---|---|---|---|
| 基础迷宫 | 已实现 | L_Maze；参考图追逃灰盒，主场地约 33.6×23.8 m；三类障碍和出生区域 | 不包含动态障碍物生成 |
| 相机 | 已实现 | 关卡中的 Arena_FixedIsometricCamera | 固定正交斜俯视，俯角 55°；显示全图，不跟随角色 |
| 基础照明与材质 | 已实现 | 关卡灯光及 Maze/Materials 下的七个原型材质 | 最终美术方向未确定 |
| 基础角色 | 已实现 | BP_MazeCharacter；模板模型与动画 | 不代表四角色架构已经确定 |
| 基础移动 | 已实现 | WASD；正常速度 420 cm/s | 不包含体力消耗或技能规则 |
| 加速 | 已实现 | IA_Sprint、IMC_Maze、角色事件图表；左 Shift 加速至 700 cm/s | 松开或取消输入恢复 420 cm/s |
| 跳跃 | 已实现 | IA_Jump、IMC_Maze、角色事件图表；Space 跳跃 | 初始跳跃速度 500 cm/s，受重力影响 |
| 下蹲 | 已实现 | IA_Crouch、IMC_Maze、BP_MazeCharacter、ABP_MazeLocomotion | 按住左 Ctrl；原生 CharacterMovement 处理碰撞、限速与站起空间 |
| 墙体碰撞 | 已实现 | 关卡墙体碰撞 | 不包含追猎命中或淘汰判定 |
| 输入接入 | 已实现 | BP_MazePlayerController、IMC_Maze | 后续输入扩展按任务定义 |
| 基础游戏类配置 | 已实现 | BP_MazeGameMode 指定角色与控制器 | 不包含追猎调度或胜负规则 |

说明：

- 当前移动、加速、跳跃和下蹲输入位于角色蓝图中，物理下蹲由原生 CharacterMovement 负责。
- 组件化原则适用于后续设计；既有逻辑迁移需另行授权。
- 已完成基础运行验证；后续改动须按影响范围回归测试。

### 3.2 规划模块拆解与状态追踪

> 以下模块按“4人轮式逃杀（1 玩家 + 3 AI）”方向拆解，遵循黑盒与组件化原则。跨模块交互统一通过 **Actor Component 黑盒接口（`GetComponentByClass`）+ Event Dispatcher** 完成，杜绝跨模块硬 `Cast To BP_MazeCharacter` / `Cast To BP_MazeGameMode`。

| 模块 | 状态 | 资产路径（已实现 / 拟定） | 核心职责与黑盒边界 | 待明确事项 |
|---|---|---|---|---|
| 1. 参与者身份与原型外观 | 已实现 | `Blueprints/Components/BPC_ChaseParticipant`、`Materials/M_ParticipantBase`、`Materials/MI_Participant_01~04`、`BP_MazeCharacter`（挂载组件）、`L_Maze` 4 出生点 `Maze_Spawn_01~04` | 维护单名角色的参与者编号、存活状态、当前猎物/猎人缓存及 4 色高对比区分材质（亮白金/正红/亮粉/亮紫）；接收淘汰指令后禁碰撞/禁输入/禁移动并隐藏；广播 `OnRelationChanged` | 全部验收通过，详见证 3.6 |
| 2. 4人轮式追猎调度 | 已实现 | `Blueprints/Components/BPC_RingMatchManager`（挂载于 `BP_MazeGameMode`）、`Input/IA_Restart`（`IMC_Maze` 绑定 `R` 键）、`BP_MazePlayerController` 终局重开接入 | 开局在 4 出生点定位 1 玩家 + 生成 3 AI 并应用 4 色材质；建立默认环 `1→2→3→4→1`（留 `bShuffleRing` 随机开关）；权威校验合法击杀并淘汰重连；2 人互追决出唯一胜者并支持终局按 `R` 键重开 | 全部验收通过，详见 3.7 |
| 3. 统一攻击与淘汰判定 | 已实现 | `Blueprints/Components/BPC_UnifiedAttack`（挂载于 `BP_MazeCharacter`）、`Input/IA_Attack`（`IMC_Maze.DefaultKeyMappings` 绑定鼠标左键） | 全员共用主动攻击：瞬发、正前方 `90 cm` 处 `70 cm` 半径球形检测（带高墙视线防穿墙校验）、`1.0 s` 冷却、不锁移动；命中后经 `BPC_RingMatchManager::SubmitAttackHit` 上报权威淘汰；附带 `0.35 s / Thickness 8.0` 球形原型视觉反馈（命中亮绿/空挥亮金） | 全部验收通过，详见 3.8 |
| 4. 迷宫导航与 AI 追逃 | 已实现 | `Content/Maze/AI/BP_MazeAIController`、`L_Maze` 导航体积 `Arena_NavMeshBounds` + `RecastNavMesh`（`Maze/Navigation`）、`DefaultEngine.ini` Recast 与 `SupportedAgents` 导航配置、`BP_MazeCharacter` 默认 AI 控制器绑定 | `ReceiveTick` 节流 `0.15 s` 驱动，3 AI 与玩家同数值（`420 / 700 cm/s`、同攻击组件）且仅沿普通走廊寻路（`AgentHeight=180` / `AgentRadius=35` / `Step=35` / `ForceRebuildOnLoad=True`）；追 + 逃滞回双状态（`520 / 820 cm`）且 2 人互追自动锁定对决态；按 `ParticipantId` 区分 Blinky（2 红直追）、Pinky（3 粉预判截击）、Clyde（4 紫距离切换游走） | 全部验收通过，详见 3.9 |
| 5. 目标指示与 UI / HUD | 已实现 | `Content/Maze/UI/BP_MazeHUD`（`BP_MazeGameMode.HUDClass`）、`Blueprints/Components/BPC_ChaseTargetIndicators`（挂载于 `BP_MazePlayerController`）、`Materials/M_TargetRing` + `MI_RingTarget` + `MI_RingHunter` | 双层提示：顶部居中实时绘制彩色存活追猎环顺序条 + 存活数 + 操作/观战提示；场上脚下实时渲染内圈亮绿（猎物）与外圈警示红（猎人）发光圆环（2 人互追自动同心双环、淘汰观战自动隐藏）；全程保持鼠标光标可见（`GameAndUI / NoCapture`），终局居中弹出胜者卡片与可点击 `RESTART (R)` 按钮 | 全部验收通过，详见 3.10 |
| 6. 逃跑野怪与成长发育机制 | 已实现 | `Blueprints/BP_MazePrey`、`AI/BP_PreyAIController`、`Materials/M_MazePrey`、`Blueprints/Components/BPC_PreyTarget`、`Blueprints/Components/BPC_PreyManager`（挂载于 `BP_MazeGameMode`）、`Blueprints/Components/BPC_GrowthProgress`（挂载于 `BP_MazeCharacter`）；接入 `BPC_UnifiedAttack` 与 `BP_MazeHUD` | 中央红色围合区（`Arena_ChaserSpawn`）作为野怪巢穴：分批出生/补刷并沿上方开口跑出迷宫扩散，场上上限 8 只（小体型胶囊半径 `22 cm`，实体 Block 不穿体；漫游 `200` / 受惊逃跑 `320 cm/s`），永不攻击人；由 `BPC_UnifiedAttack` 命中 1 击必杀，死后冷却从中央红框错峰补刷；递增经验升级（`[0,1,3,6,10]`）并放大攻击范围，淘汰不掉经验；HUD 展示 `LV.X EXP: A/B` | 全部验收通过，详见 3.11 |
| 7. 远期扩展与 4 线量产 | 进行中 / TBD | `Blueprints/Characters/`、`Characters/`、`Prey/`、`Environment/`、`Audio/`、`VFX/` 等独占目录 | 4 角色 3D 资产与差异化技能（继承 `BP_MazeCharacter` 与 `BPC_PrimarySkillBase`，读取 `BPC_GrowthProgress` 强化）、AI 刷野发育/追逃进阶策略与野怪生态、场景风格化美术、UI 与视听反馈 | 详见第 5 节 4 线并行协作规划 |

> 以上 6 个核心模块及 2 处封板扩展口均已构建验收完成（0 Error / 0 Warning），进入第 5 节 4 线并行开发阶段。

### 3.3 下蹲模块实现记录

- 状态：已实现，完成 PIE 运行验证。
- 输入：IA_Crouch（Digital Bool），IMC_Maze 绑定 Left Control。
- 节点连接：IA_Crouch Started → Crouch；Completed / Canceled → UnCrouch；Target 均为 Self。
- 原生移动配置：Can Crouch = true；Crouched Half Height = 60 cm；Max Walk Speed Crouched = 180 cm/s。
- 保留现有站立胶囊尺寸；本次测试的站立半高为 90 cm，下蹲半高为 60 cm。
- 松开按键后，若头顶空间不足，保持实际蹲姿；移出障碍后由原生移动组件自动站起。
- 蹲姿下按 Shift，实际移动上限仍为 180 cm/s；站起后按原有加速输入恢复正常速度或加速速度。
- 蹲姿下保留原生 Character 的跳跃限制；本次未增加“按跳跃自动站起”机制。
- 动画：角色使用项目专用 ABP_MazeLocomotion，保留原有站立/行走/跳跃链路，并按实际下蹲状态混合蹲姿待机与前进动画。
- 动画蓝图复用模板中的原生 MovementComponent 引用，通过 IsCrouching 更新 MazeCrouching；通过现有 ShouldMove 选择蹲姿移动或待机。
- 动画来源：UE 5.8 自带蹲姿示例动画，已保存为使用项目现有 SK_Mannequin 骨骼的独立资源，不依赖 MoverExamples 插件。
- 黑盒边界：复用 Character 原生移动能力，未新增跨项目模块 Cast、BPI 或 Event Dispatcher；不涉及收集、追捕或回合逻辑。
- 验证：140 cm 净高临时测试障碍下，站立被阻挡、蹲姿可穿过、受阻不能站起、移出后自动站起均通过；蹲姿头部实际降低约 66 cm。
- 回归验证：站立 Shift 加速、松开恢复速度、跳跃及落地通过。
- 清理：测试障碍仅生成在 PIE 临时世界中，结束运行即销毁；未向正式关卡添加测试障碍或 Print String 节点。
- Editor 手动测试：Play 后点击视口；按住左 Ctrl 并使用 WASD 蹲行，松开站起；再测试 Shift 加速和 Space 跳跃。
- 当前参数为可调整的基础通行参数，不代表正式地图的钻行净高已经确定。

### 3.4 追逃地图设计说明与当前模式衔接

- 现有地形基础：沿用已搭建的 `L_Maze` 灰盒场地（约 33.6×23.8 m，连续外圈 + 多条内侧回环 + 蓝色高墙 + 2 处橙色跳跃矮墙 + 2 处绿色下蹲横梁），不创建额外关卡。
- 面向“4人轮式逃杀（1 玩家 + 3 AI）”的衔接方式：
  - **出生点扩展（已实现）**：在保留原有 `Arena_RunnerSpawn` 与 `Arena_ChaserSpawn` 的基础上，已在 `L_Maze` 的 `Maze/Gameplay/SpawnPoints` 文件夹下放置 4 个带 Tag（`MazeSpawn`、`Spawn_1~4`）的 `TargetPoint` 出生点：
    - **Maze_Spawn_01（左上象限）**：`(940.5, -346.5, 100.0)`，`Yaw = -90°`（左上橙色跳跃矮墙正下方口袋）；
    - **Maze_Spawn_02（右上象限）**：`(-346.5, 940.5, 100.0)`，`Yaw = 180°`（右上绿色下蹲横梁正下方口袋）；
    - **Maze_Spawn_03（左下象限）**：`(162.6, -975.8, 100.0)`，`Yaw = 90°`（左下绿色下蹲横梁正上方口袋）；
    - **Maze_Spawn_04（右下象限）**：`(-975.8, 162.6, 100.0)`，`Yaw = 0°`（右下橙色跳跃矮墙正上方口袋）。
    - 四个口袋均连通普通走廊出口且留有充裕通道净空，确保仅沿普通走廊寻路的 AI 均可正常进出，不会被矮墙/低梁困住。
  - **导航与障碍通行**：已验证四处捷径关闭时普通走廊仍全连通。现阶段 AI 仅沿普通走廊通过 `NavMesh` 寻路；玩家可利用跳跃矮墙与下蹲横梁进行捷径追击或甩脱。
  - **原 1v1 占位元素移出主线**：原 1v1 设想中的小黄豆、四角能量豆、左右跨边传送不再作为现阶段玩法目标；如后续版本重新启用再另行立项。

### 3.5 追逃地图灰盒实现记录

- 资产为 `Content/Maze/Maps/L_Maze.umap`。启动关卡与默认游戏关卡沿用该资源。
- 当前采用参考概念图的路线改编方案。约 33.6×23.8 m 的连续外圈围绕多条内侧回环，中央红色围合区朝画面上方开口，逃跑者从底边可向左右分流。
- 通道尺寸按 70 cm 布局网格调整。高墙 220 cm，中央出生区围墙 135 cm，以便固定相机看清内部。布局绕世界 Z 轴旋转 45°。
- 左上、右下各放置一个 80 cm 高的橙色跳跃矮墙。右上、左下各放置一个净空 140 cm 的绿色下蹲横梁。四处捷径皆有普通通道可绕行。
- 相机为固定正交俯视，宽度 4200 cm，俯角 55°，偏航 45°，画幅 16:9。
- 大纲分类为 `Maze/Geometry/HighWalls`、`JumpHurdles`、`CrouchBeams` 和 `Floor`。相机、出生区和照明分别组织在 `Maze/Camera`、`Maze/Gameplay` 和 `Maze/Lighting`。
- 当前单人模式使用 `Arena_RunnerSpawn` PlayerStart。中央 `Arena_ChaserSpawn` TargetPoint 供后续接入追逐者。
- 场景由原生 Actor 和现有材质组成，沿用角色移动蓝图与碰撞配置，无新增跨模块接口。
- 编辑器验证覆盖默认出生、固定镜头、移动与加速、两处矮墙步行阻挡和跳越、两处低梁站立阻挡与下蹲通行、出梁自动站起。布局采样确认四处捷径关闭时普通走廊仍然连通。
- Review 时进入 Play，WASD 移动、空格跳跃、左 Ctrl 下蹲、左 Shift 加速。
- 豆子、跨边传送、双人接入与胜负规则待定。

### 3.6 模块 1 实现记录（参与者身份与原型外观）

- 模块名称：参与者身份与原型外观
- 状态：已实现（完成 UE 5.8 编译与全量自动化验证）
- 已确认需求：单角色参与者编号、存活状态、当前猎物/猎人缓存、4 色高对比原型材质（亮白金/正红/亮粉/亮紫）全槽覆盖、淘汰后本地隐藏/禁碰撞/禁输入/停移动且保留固定观战视角；`L_Maze` 四象限内侧口袋补齐 4 个带 Tag 出生点。
- 明确不包含的内容：4 人生成与追猎环调度（模块 2）、统一攻击判定（模块 3）、NavMesh 与 AI（模块 4）、脚下光圈与 HUD（模块 5）。
- 资产路径：
  - `Content/Maze/Blueprints/Components/BPC_ChaseParticipant.uasset`
  - `Content/Maze/Materials/M_ParticipantBase.uasset`、`MI_Participant_01` ~ `MI_Participant_04.uasset`
  - `Content/Maze/Blueprints/BP_MazeCharacter.uasset`（挂载 `BPC_ChaseParticipant`，既有移动/加速/跳跃/下蹲逻辑零修改）
  - `Content/Maze/Maps/L_Maze.umap`（`Maze/Gameplay/SpawnPoints/Maze_Spawn_01~04`）
- 变量及其拥有者：`BPC_ChaseParticipant` 拥有 `ParticipantId (Int=0)`、`bIsAlive (Bool=True)`、`CurrentTarget (Actor)`、`CurrentHunter (Actor)`、`DisplayMaterial (MaterialInterface)`。
- 公开黑盒接口（Actor Component 模式）：`GetParticipantState`（Pure）、`SetRingRelation(NewTarget, NewHunter)`、`ApplyAppearance(InParticipantId, InDisplayMaterial)`、`ApplyElimination(Eliminator)`。
- 输出事件：`BPC_ChaseParticipant::OnRelationChanged(NewTarget, NewHunter)`。
- 外部依赖：仅依赖引擎原生组件（`SkeletalMeshComponent`、`CharacterMovementComponent`、`Controller`），零跨项目蓝图 `Cast To`。
- 实现及验证结果：
  - `BPC_ChaseParticipant` 与 `BP_MazeCharacter` 编译零错误节点；
  - 初始状态 `GetParticipantState()` 返回 `(0, True, None, None)` 通过；
  - `ApplyAppearance` 循环覆盖 `SK_Mannequin` 全部 2 个材质槽，亮白金/正红切换验证通过；
  - `SetRingRelation` 去重更新与 `OnRelationChanged` 注册验证通过；
  - `ApplyElimination` 幂等生效，验证隐藏（`Hidden=True`）、禁碰撞（`Collision=False`）、移动停止（`MOVE_NONE`）及目标/猎人清零通过；
  - `L_Maze` 中 4 个 `MazeSpawn` 出生点存在且坐标/Tag/朝向验收通过；无任何临时测试节点残留。

### 3.7 模块 2 实现记录（4人轮式追猎调度）

- 模块名称：4人轮式追猎调度
- 状态：已实现（完成 UE 5.8 零错误/零警告编译与全生命周期自动化验证）
- 已确认需求：开局将玩家定位至 `Maze_Spawn_01` 并在 `Maze_Spawn_02~04` 生成 3 名角色、下发 4 色材质与编号、建立默认闭环 `1→2→3→4→1`（预留 `bShuffleRing` 随机开关）；权威校验合法击杀关系（仅允许存活猎人淘汰当前唯一猎物）；淘汰后移出并自动重连闭环；2 人互追决出最后 1 名唯一胜者；终局后按 `R` 键重开（且玩家提前被淘汰后保留固定全图观战视角并可按 `R` 重开）。
- 明确不包含的内容：主动攻击输入与近战检测（模块 3）、NavMesh 与 AI 追逃大脑（模块 4）、HUD 环条与脚下光圈（模块 5）。
- 资产路径：
  - `Content/Maze/Blueprints/Components/BPC_RingMatchManager.uasset`（挂载于 `BP_MazeGameMode`）
  - `Content/Maze/Input/IA_Restart.uasset`（Digital Bool，`IMC_Maze` 绑定 `R` 键）
  - `Content/Maze/Blueprints/BP_MazeGameMode.uasset`、`BP_MazePlayerController.uasset`
- 变量及其拥有者：`BPC_RingMatchManager` 拥有 `AliveParticipants (Array<Actor>)`、`bMatchActive (Bool)`、`MatchWinner (Actor)`、`bShuffleRing (Bool=False)`、`ParticipantClass (Class=BP_MazeCharacter)`、`ParticipantMaterials (Array<MaterialInterface>=MI_Participant_01~04)`。
- 公开黑盒接口：`InitializeMatch(InPlayerPawn)`、`RebuildRingRelations()`、`SubmitAttackHit(Attacker, Victim) -> Bool`、`QueryAliveParticipants()`（Pure）、`RequestRestartMatch()`。
- 输出事件：`OnRingUpdated(AliveCount)`、`OnParticipantEliminated(Victim, Killer, RemainingCount)`、`OnMatchFinished(Winner)`。
- 外部依赖：仅经由 `GetComponentByClass(BPC_ChaseParticipant)` 与角色身份组件交互，零跨项目蓝图 `Cast To`。
- 实现及验证结果：
  - `BPC_RingMatchManager`、`BP_MazeGameMode`、`BP_MazePlayerController` 零错误、零警告编译通过；
  - 开局 4 人生成与 4 色材质（`MI_Participant_01~04`）及初始闭环 `1→2→3→4→1` 验证通过；
  - 非法击杀（打自己猎人、打非目标、自击、已淘汰者出手、终局后出手）全部拦截返回 `False`；
  - 完整淘汰链路验证通过：`1` 杀 `2` 重连 `1→3→4→1` → `3` 杀 `4` 重连互追 `1↔3` → `3` 杀 `1` 决出唯一胜者 `3`（`bMatchActive=False`、`AliveCount=1`）；
  - 所有临时测试 Actor 均已销毁，蓝图零临时节点残留。

### 3.8 模块 3 实现记录（统一攻击与淘汰判定）

- 模块名称：统一攻击与淘汰判定
- 状态：已实现（完成 UE 5.8 零错误/零警告编译与全部 5 项自动化验证）
- 已确认需求：全员（玩家与 AI）共用统一主动攻击组件；玩家鼠标左键触发，AI 经同一公开函数 `RequestAttackAtLocation` 触发；默认无自定义技能组件时执行角色正前方近战球形检测（含防穿高墙射线校验）、瞬发判定、`1.0 s` 冷却（空挥也进冷却）、原型期不锁移动，命中后提交 `BPC_RingMatchManager::SubmitAttackHit` 执行权威淘汰与闭环重连，并附带 `0.35 s / Thickness 8.0` 球形视觉反馈（命中亮绿 / 空挥亮金）。
- 明确不包含的内容：NavMesh 与 3 种吃豆人性格 AI 追逃（模块 4）、HUD 环条与脚下双色光圈（模块 5）、正式挥击动画与粒子特效。
- 资产路径：
  - `Content/Maze/Input/IA_Attack.uasset`（Digital Bool，`IMC_Maze` 绑定 `LeftMouseButton`）
  - `Content/Maze/Blueprints/Components/BPC_UnifiedAttack.uasset`（挂载于 `BP_MazeCharacter`）
  - `Content/Maze/Blueprints/BP_MazeCharacter.uasset`（挂载组件并接入 `IA_Attack -> RequestAttack`，既有移动逻辑零修改）
- 变量及其拥有者：`BPC_UnifiedAttack` 拥有 `AttackForwardOffset (Real=90.0)`、`AttackSphereRadius (Real=70.0)`、`AttackCooldown (Real=1.0)`、`LastAttackTime (Real=-100.0)`、`bShowAttackFeedback (Bool=True)`、`AttackObjectTypes (Array=[Pawn])`。
- 公开黑盒接口：`CanAttack() -> Bool`（Pure）、`IsPathClearToTarget(OwnerActor, CandidateActor) -> Bool`、`RequestAttack() -> bAttackStarted (Bool)`。
- 输出事件：`OnAttackExecuted(Attacker, bDidEliminate)`。
- 外部依赖：仅通过 `GetComponentByClass` 访问自身 `BPC_ChaseParticipant` 与 GameMode 上的 `BPC_RingMatchManager`，零跨项目蓝图 `Cast To`。
- 实现及验证结果：
  - `BPC_UnifiedAttack` 与 `BP_MazeCharacter` 零错误、零警告编译通过；
  - 冷却机制验证通过（首次出手返回 `True`，1.0 s 内连点 `CanAttack`/`RequestAttack` 返回 `False`）；
  - 防穿墙视线校验通过（空旷走廊 `True`，被 220 cm 高墙隔断 `False`）；
  - 正前方球形方向检测通过（正前方 110 cm 命中、背身 180° 未误命中）；
  - 已淘汰角色禁攻击验证通过；全部临时测试对象已销毁，零残留节点。

### 3.9 模块 4 实现记录（迷宫导航与 AI 追逃）

- 模块名称：迷宫导航与 AI 追逃
- 状态：已实现（完成 UE 5.8 零错误/零警告编译与自动化验证）
- 已确认需求：在 `L_Maze` 铺设仅覆普通走廊的导航网格（不跨 80 cm 跳跃矮墙、不钻 140 cm 下蹲横梁）；3 名 AI 共用轻量 Timer（`0.15 s`）驱动的单一控制器 `BP_MazeAIController`，与玩家同数值（`420 / 700 cm/s` 及同一攻击组件），具备**追 + 逃双状态**（含迟滞防抖与 2 人互追锁对决态），按身份 ID 区分吃豆人三性格（2 红 Blinky 直追 / 3 粉 Pinky 预判截击 / 4 紫 Clyde 距离切换游走），贴近且面向目标时自动调用 `BPC_UnifiedAttack::RequestAttack`。
- 明确不包含的内容：AI 通过 `NavLinkProxy` 跨矮墙/钻低梁、独立 BehaviorTree/Blackboard 资产、HUD 环条与脚下光圈（模块 5）。
- 资产路径：
  - `Content/Maze/AI/BP_MazeAIController.uasset`
  - `Content/Maze/Blueprints/BP_MazeCharacter.uasset`（CDO 设置 `AIControllerClass = BP_MazeAIController`、`AutoPossessAI = PlacedInWorldOrSpawned`）
  - `Content/Maze/Maps/L_Maze.umap`（`Maze/Navigation/Arena_NavMeshBounds` 与 `RecastNavMesh`）
  - `Config/DefaultEngine.ini`（`NavigationSystemV1` 与 `RecastNavMesh` 站立尺寸与动态生成配置）
- 变量及其拥有者：`BP_MazeAIController` 拥有 `DecisionInterval (0.15)`、`EvadeTriggerDistance (520)`、`EvadeSafeDistance (820)`、`bIsEvading (False)`、`PinkyLookAheadDistance (320)`、`PinkyDirectKillDistance (260)`、`ClydeScatterDistance (480)`、`ClydeHomeCorner (-975.8, 162.6, 100.0)`、`AttackTriggerDistance (155)`、`BaseMoveSpeed (420)`、`SprintMoveSpeed (700)`、`SprintChaseDistance (650)`。
- 公开黑盒函数：`ComputeChaseGoal(SelfPawn, TargetActor, ParticipantId)`、`ComputeEvadeGoal(SelfPawn, HunterActor)`、`TickAIDecision()`。
- 外部依赖：仅通过 `GetComponentByClass` 读取 `BPC_ChaseParticipant` 与调用 `BPC_UnifiedAttack::RequestAttack`，零跨项目蓝图 `Cast To`。
- 实现及验证结果：
  - `BP_MazeAIController` 与 `BP_MazeCharacter` 零错误、零警告编译通过；
  - `Arena_NavMeshBounds`（覆盖范围 `2333.5 × 2333.5 × 300 cm`）与 `RecastNavMesh`（`AgentHeight=180`、`AgentRadius=35`、`RuntimeGeneration=Dynamic`）已保存至 `L_Maze.umap`；
  - 3 性格目标计算验收通过（Blinky 直追、Pinky 近距直扑、Clyde 远追近游走回角落）；
  - 追/逃双状态滞回验收通过（1000 cm 追击 420 → 400 cm 切逃离 700 → 650 cm 滞回保持逃离 → 900 cm 恢复追击）；
  - 2 人互追（`Target == Hunter`）锁定对决不逃跑并 700 加速贴身验收通过；全部临时测试对象已清理。

### 3.10 模块 5 实现记录（目标指示与 UI / HUD）

- 模块名称：目标指示与 UI / HUD
- 状态：已实现（完成 UE 5.8 零错误/零警告编译与自动化验证）
- 已确认需求：双层目标指示（屏幕顶部实时存活追猎环颜色顺序条 + 场上脚下双色发光圆环分别标出玩家当前的猎物与追自己的猎人）；玩家提前被淘汰进入观战时自动隐藏光圈并显示观战状态；终局决出唯一胜者后居中展示胜者结算卡片，自动显示鼠标指针并支持点击 `RESTART (R)` 按钮或按 `R` 键重开关卡。
- 明确不包含的内容：体力条、历史战绩记分板、正式美术字效与自定义中文字体包（现阶段 HUD 使用纯英数徽章避免默认字体缺字方块）。
- 资产路径：
  - `Content/Maze/Materials/M_TargetRing.uasset`、`MI_RingTarget.uasset`（亮翠绿）、`MI_RingHunter.uasset`（警示红）
  - `Content/Maze/Blueprints/Components/BPC_ChaseTargetIndicators.uasset`（挂载于 `BP_MazePlayerController`）
  - `Content/Maze/UI/BP_MazeHUD.uasset`（设为 `BP_MazeGameMode.HUDClass`）
  - `Content/Maze/Blueprints/BP_MazePlayerController.uasset`、`BP_MazeGameMode.uasset`
- 变量及其拥有者：
  - `BPC_ChaseTargetIndicators` 拥有 `RingMesh (/Engine/BasicShapes/Plane)`、`TargetRingMaterial`、`HunterRingMaterial`、`TargetRingActor`、`HunterRingActor`。
  - `BP_MazeHUD` 拥有 `ParticipantColors (Array<LinearColor>)`、`ParticipantLabels (Array<String>: 1 YOU / 2 BLINKY / 3 PINKY / 4 CLYDE)`。
- 外部依赖：仅通过 `GetComponentByClass` 只读查询 `BPC_RingMatchManager::QueryAliveParticipants` 与 `BPC_ChaseParticipant::GetParticipantState`，点击重开调用 `RequestRestartMatch`，零跨项目蓝图 `Cast To`。
- 实现及验证结果：
  - `M_TargetRing`、`MI_RingTarget`、`MI_RingHunter` 编译保存通过；
  - `BPC_ChaseTargetIndicators`、`BP_MazePlayerController`、`BP_MazeHUD`、`BP_MazeGameMode` 全部零错误、零警告编译通过；
  - HUD 4 角色颜色与标签映射校验通过；
  - 脚下双色光圈验证通过（绿圈准确追踪目标 P2 位于 `Z=3.5`、红圈准确追踪猎人 P4 位于 `Z=2.5`、玩家淘汰进入观战后双环自动隐藏）；
  - 全部临时测试对象已销毁，零残留节点。

### 3.11 模块 6 实现记录（逃跑野怪与成长发育机制）

- 模块名称：逃跑野怪与成长发育机制（由静态豆子演化而来，与轮式猎杀组成双核心驱动）
- 状态：已实现（完成 UE 5.8 零错误/零警告编译与全部 4 项端到端自动化验收）
- 已确认需求（总监拍板结果）：
  1. **野怪定位与移动逃避**：野怪（逃跑豆怪）**永不攻击任何人**；沿 `L_Maze` 普通走廊 `NavMesh` 移动——平时低速漫游（默认 `200 cm/s`），感知到附近存活角色进入警戒半径（如 `420 cm`）即背向逃跑（默认 `320 cm/s`，低于角色步行 `420` 与冲刺 `700`，保证可追上击杀）。
  2. **中央红框巢穴出生、扩散与补刷（复用现有中央红色围合区）**：
     - **不直接在走廊预铺**：所有野怪统一从关卡中央红色围合区（复用现有 `Arena_ChaserSpawn` 区域）出生与补刷，随后像经典吃豆人出笼一样沿红框上方开口跑出并向迷宫走廊扩散；
     - 场上同时维持 **6–10 只**（默认上限 `8` 只）；为避免红框出口拥堵，开局按短间隔（如每 `0.8–1.0 s` 出笼 1 只）分批放出至上限，出笼后先朝开口外侧迷宫走廊散开再进入漫游/逃跑循环；
     - 原型期默认 **1 击必杀**（`MaxHP = 1`，预留可配置），**直接复用 `BPC_UnifiedAttack`**（前方球形判定 + 防高墙穿透射线 + `1.0 s` 冷却）命中即击杀；
     - 被击杀后隐藏并禁用碰撞、停止导航；**中央红框重生队列与错峰出笼由 `BPC_PreyManager` 唯一掌管**（记录每只阵亡野怪的冷却到期时间，并按最小出笼间隔如 `0.8–1.0 s` 依次在中央红框唤醒跑出），杜绝未来 AOE 技能同时击杀多只野怪时在出口叠罗汉卡死。
  3. **碰撞规则（方案 B：实体不可穿体 + 小体型胶囊）**：
     - 野怪对墙体和角色胶囊均为 **Block（不可穿过）**，提供真实的逼入墙角捕猎手感；
     - 胶囊半径设为小体型约 **`22 cm`**（直径 `44 cm`），与 `70 cm` 直径角色在 `140 cm` 宽普通走廊并排共 `114 cm < 140 cm`，可侧身错开避免彻底堵死通道。
  4. **递增经验成长与现阶段占位挂钩**：
     - 成长等级采用**等级越高所需经验越多**的可配置递增阈值数组 `LevelThresholds`（拟定默认累计 `[0, 1, 3, 6, 10]`，即升至 `Lv.2~Lv.5` 净需击杀依次递增为 **`1 / 2 / 3 / 4`**，累计 10 只满级 `Lv.5`，匹配场上 8 只逃跑野怪的快节奏对局）。
     - 同步计算成长倍率 `GrowthScale`（拟定默认每级 `+15%`，即 `1.00 / 1.15 / 1.30 / 1.45 / 1.60`）。
     - 现阶段（统一近战攻击占位期）：`BPC_UnifiedAttack` 在执行球形检测与绘制调试球时，读取自身 `BPC_GrowthProgress::GrowthScale` 按比例放大有效前伸偏移与球形半径，使刷野变强肉眼可见。
     - 面向未来扩展边界：未来 4 角色差异化技能（如橡皮人点击目标位置伸长手臂、犀牛砸地圆形范围伤害等）只需只读 `BPC_GrowthProgress` 获取等级/倍率或监听升级事件，完全不与野怪系统耦合。
  5. **AI 占位边界与淘汰规则**：
     - 3 名 AI 仍保持当前追逃占位策略，暂不编写专门找怪刷野策略（但 AI 挥击若扫到野怪，共用同一 `BPC_UnifiedAttack` 入口可自然击杀获得经验）；
     - 角色被淘汰时不掉落/不继承经验（4A），保持机制纯粹。
  6. **HUD 原型展示**：在现有 `BP_MazeHUD` 顶部栏新增玩家当前的经验进度与等级显示（格式 `LV.X   EXP: A/B`，满级显示 `MAX`）。
- 明确不包含的内容：
  - 橡皮人、犀牛等 4 角色具体差异化技能实现（留待后续立项）；
  - AI 主动寻路刷野或权衡发育/猎杀的智能决策；
  - 具备攻击性的野怪、淘汰爆经验、多血量 Boss 怪、正式美术模型与特效音效。
- 资产路径：
  - `Content/Maze/Materials/M_MazePrey.uasset`（高对比原型材质，避开场地青/橙/绿与 4 角色金/红/粉/紫，如亮青白/荧光薄荷色）
  - `Content/Maze/Blueprints/Components/BPC_PreyTarget.uasset`（野怪受击/重生黑盒组件）
  - `Content/Maze/AI/BP_PreyAIController.uasset`（轻量漫游 + 受惊背向逃跑控制器，走普通走廊 NavMesh）
  - `Content/Maze/Blueprints/BP_MazePrey.uasset`（逃跑野怪 Character，小胶囊半径 `22 cm`，Block 角色与墙体，挂载 `BPC_PreyTarget`）
  - `Content/Maze/Blueprints/Components/BPC_PreyManager.uasset`（挂载于 `BP_MazeGameMode`：开局批量生成与维护 6–10 只野怪）
  - `Content/Maze/Blueprints/Components/BPC_GrowthProgress.uasset`（挂载于 `BP_MazeCharacter`：单角色经验与成长组件）
  - 轻量接入修改：`BP_MazeCharacter`（挂载 `BPC_GrowthProgress`）、`BP_MazeGameMode`（挂载 `BPC_PreyManager`）、`BPC_UnifiedAttack`（只读 `GrowthScale` 缩放攻击范围，并支持命中 `BPC_PreyTarget`）、`BP_MazeHUD`（显示玩家经验与等级）。
- 变量及其拥有者：
  - `BPC_PreyTarget`：`ExpValue (Int=1)`、`MaxHP (Int=1)`、`CurrentHP (Int=1)`、`bIsAlive (Bool=True)`（不持有出生点与重生计时，专注受击/死亡/复活执行）。
  - `BP_PreyAIController`：`DecisionInterval (Real=0.2)`、`FleeTriggerDistance (Real=420.0)`、`WanderSpeed (Real=200.0)`、`FleeSpeed (Real=320.0)`。
  - `BPC_PreyManager`：`PreyClass (BP_MazePrey)`、`MaxPreyCount (Int=8)`、`RespawnCooldown (Real=12.0)`、`ReleaseInterval (Real=0.85)`、`NestLocation (Vector=Arena_ChaserSpawn)`、`SpawnedPreys (Array<Actor>)`、`NextRespawnTimes (Array<Real>)`（唯一拥有红框巢穴与错峰重生队列）。
  - `BPC_GrowthProgress`：`Experience (Int=0)`、`GrowthLevel (Int=1)`、`MaxGrowthLevel (Int=5)`、`LevelThresholds (Array<Int>=[0, 1, 3, 6, 10])`、`ScalePerLevel (Real=0.15)`、`GrowthScale (Real=1.0)`（纯数据/事件组件，零对外依赖）。
- 黑盒接口与输出事件：详见第 4.1 节与第 4.2 节。
- 外部依赖（严格单向无环、零硬引用）：
  - `BPC_UnifiedAttack` 对 `BPC_GrowthProgress` 与 `BPC_PreyTarget` 均为 `IsValid` 可选调用：先按 `GrowthScale` 缩放攻击范围，命中循环中对 `BPC_PreyTarget` 调用 `TryKillByAttack(OwnerActor)` 记为命中反馈且**不提前 `Break`（防止野怪替追猎目标挡刀）**，同时照常经 `BPC_RingMatchManager::SubmitAttackHit` 校验玩家/AI 淘汰；
  - `BP_PreyAIController` 仅通过已有只读接口 `BPC_RingMatchManager::QueryAliveParticipants()` 获取存活角色列表以计算受惊躲避，绝不使用 `GetAllActorsOfClass(BP_MazeCharacter)`；
  - `BPC_PreyTarget` 仅通过 `GetComponentByClass(BPC_GrowthProgress)` 向击杀者交付经验并广播 `OnPreyKilled`；
  - `BP_MazeHUD` 仅通过 `GetComponentByClass(BPC_GrowthProgress)` 只读查询玩家成长状态；全链路零 `Cast To BP_MazeCharacter` / `Cast To BP_MazeGameMode`，且不改动 `L_Maze.umap`、`BPC_ChaseParticipant`、`BPC_RingMatchManager`、`BP_MazeAIController`。
- 实现及验证结果：
  - `M_MazePrey`、`BPC_GrowthProgress`、`BPC_PreyTarget`、`BP_PreyAIController`、`BP_MazePrey`、`BPC_PreyManager`、`BP_MazeCharacter`、`BP_MazeGameMode`、`BPC_UnifiedAttack`、`BP_MazeHUD` 全部 0 Error / 0 Warning 编译保存通过；
  - 递增升级曲线验证通过：击杀第 `1 / 3 / 6 / 10` 只精准升级（净需 `1 / 2 / 3 / 4`），第 11 只保持满级 `Lv.5` 不越界，`GrowthScale` 精确对应 `1.00 / 1.15 / 1.30 / 1.45 / 1.60`；
  - 中央红框巢穴验证通过：`BPC_PreyManager::SpawnMazePreys` 生成 8 只 `BP_MazePrey`（半径 `22.0 cm`、`Pawn` 实体碰撞 Profile），初始静默等待错峰释放；
  - 击杀与统一攻击闭环验证通过：`RespawnAtLocation` 唤醒与 `TryKillByAttack` 1 击必杀（幂等隐藏禁碰发经验）通过；`BPC_UnifiedAttack::RequestAttack` 实测击杀前方野怪并自动增加击杀者经验通过；
  - 全部临时测试对象已销毁，`Content/Maze/` 目录整洁无多余文件。

### 3.12 封板扩展预留口实现记录（并行开发前封板）

- 状态：已实现（全部 6 个相关蓝图 0 Error / 0 Warning 编译保存，5/5 自动化回归验收通过）。
- **预留口 1 — 角色主攻击多态技能路由**：
  - 新增 `Content/Maze/Blueprints/Components/BPC_PrimarySkillBase`，暴露可 Override 的 `ExecuteSkillAtLocation(AimWorldLocation) -> bAttackStarted`。
  - `BPC_UnifiedAttack` 新增 `RequestAttackAtLocation(AimWorldLocation)`：检测 Owner 是否挂载了 `BPC_PrimarySkillBase` 子类技能组件；若已挂载，经 `BPC_ChaseParticipant::bOutIsAlive` 存活保护（防观战误触）后多态派发至 `ExecuteSkillAtLocation`；未挂载时自动回退默认近战 `RequestAttack()`。
  - `BP_MazeCharacter` 新增可 Override 的 `ExecutePrimaryAttack(AimWorldLocation)`，并将左键 `IA_Attack` 改为传入光标地面落点（未命中回退正前方 `300 cm`）。
  - `BP_MazeAIController::TickAIDecision` 升级调用 `RequestAttackAtLocation(Target.Location)`。
- **预留口 2 — 4 槽差异化角色类配置**：
  - `BPC_RingMatchManager` 新增可编辑 4 槽 `ParticipantClasses` 数组（默认 4 槽全填 `BP_MazeCharacter`），更新 `SpawnOrPlaceAtTag(SlotIndex)` 使用强类型局部变量 `ResolvedClass (Class<Actor>)` 做越界与有效性保护并回退 `ParticipantClass`，`InitializeMatch` 按 `0~3` 槽位生成。
- **协作配置文件**：根目录已补齐标准 UE5 `.gitignore`、Git LFS `.gitattributes` 及双语 `README.md` / `README.zh-CN.md`。

### 3.13 后续模块记录模板

每个模块开始实现前补全以下信息：

- 模块名称：
- 状态：
- 已确认需求：
- 明确不包含的内容：
- 资产路径：
- 变量及其拥有者：
- 输入接口：
- 输出事件：
- 外部依赖：
- Editor 内测试步骤：
- 验收标准：
- 待删除的临时测试节点：
- 实现及验证结果：

## 4. 接口与事件注册表

> 以下为“4人轮式逃杀（1 玩家 + 3 AI）”的跨模块通信协议注册表。
> 设计约束：采用 **Actor Component 黑盒接口（`GetComponentByClass`）+ Event Dispatcher** 完成跨模块交互，严禁在角色、AI、攻击组件与调度组件间通过 `Cast To BP_MazeCharacter` / `Cast To BP_MazeGameMode` 建立硬引用。
> 已有 `IA_Move`、`IA_Sprint`、`IA_Jump`、`IA_Crouch`、`IA_Attack`、`IA_Restart` 属于输入动作，不属于本注册表的跨模块协议。

### 4.1 跨模块黑盒接口注册表（Actor Component 公开协议）

| 组件资产路径 | 公开函数 | 调用方 | 宿主 / 实现方 | 输入参数 | 输出参数 | 职责与调用约束 | 状态 |
|---|---|---|---|---|---|---|---|
| `Content/Maze/Blueprints/Components/BPC_ChaseParticipant` | `GetParticipantState` | `BPC_RingMatchManager`、`BP_MazeAIController`、UI | `BPC_ChaseParticipant`（挂载于角色） | 无 | `OutParticipantId (Int)`、`bOutIsAlive (Bool)`、`OutCurrentTarget (Actor)`、`OutCurrentHunter (Actor)` | Pure 只读查询角色身份、存活态及当前追逃关系 | 已实现 |
| `Content/Maze/Blueprints/Components/BPC_ChaseParticipant` | `SetRingRelation` | `BPC_RingMatchManager` | `BPC_ChaseParticipant` | `NewTarget (Actor)`、`NewHunter (Actor)` | 无 | 调度层在建环或淘汰重连后下发最新猎物与猎人引用（内部去重并触发 `OnRelationChanged`） | 已实现 |
| `Content/Maze/Blueprints/Components/BPC_ChaseParticipant` | `ApplyAppearance` | `BPC_RingMatchManager` | `BPC_ChaseParticipant` | `InParticipantId (Int)`、`InDisplayMaterial (MaterialInterface)` | 无 | 开局应用 4 色原型区分材质（自动覆盖骨骼网格全部材质槽）与身份编号 | 已实现 |
| `Content/Maze/Blueprints/Components/BPC_ChaseParticipant` | `ApplyElimination` | `BPC_RingMatchManager` | `BPC_ChaseParticipant` | `Eliminator (Actor)` | 无 | 接收调度层权威淘汰指令，幂等执行隐藏、禁碰撞、禁输入、停移动及清零关系 | 已实现 |
| `Content/Maze/Blueprints/Components/BPC_UnifiedAttack` | `RequestAttack` / `CanAttack` | `BPC_UnifiedAttack::RequestAttackAtLocation` | `BPC_UnifiedAttack`（挂载于角色） | 无 | `bAttackStarted (Bool)` / `bCanAttack (Bool)` | 默认统一近战主动攻击与冷却查询入口；无自定义技能组件时自动执行近战球形与防穿墙判定 | 已实现 |
| `Content/Maze/Blueprints/Components/BPC_UnifiedAttack` | `RequestAttackAtLocation` | `BP_MazeCharacter::ExecutePrimaryAttack`、`BP_MazeAIController::TickAIDecision` | `BPC_UnifiedAttack`（挂载于角色） | `AimWorldLocation (Vector)` | `bAttackStarted (Bool)` | 主攻击统一路由器：若角色挂载了 `BPC_PrimarySkillBase` 子类技能组件，经存活保护后多态派发至 `ExecuteSkillAtLocation(AimWorldLocation)`；否则自动回退默认近战 `RequestAttack()` | 已实现 |
| `Content/Maze/Blueprints/Components/BPC_PrimarySkillBase` | `ExecuteSkillAtLocation` | `BPC_UnifiedAttack::RequestAttackAtLocation` | `BPC_PrimarySkillBase`（未来角色技能组件继承基类） | `AimWorldLocation (Vector)` | `bAttackStarted (Bool)` | 差异化主攻击技能虚函数插槽：子类组件只需 Override 本函数，读取 `BPC_GrowthProgress` 并按需调用 `BPC_RingMatchManager::SubmitAttackHit` / `BPC_PreyTarget::TryKillByAttack`，玩家左键落点与 AI 目标坐标自动共用 | 已实现 |
| `Content/Maze/Blueprints/BP_MazeCharacter` | `ExecutePrimaryAttack` | `BP_MazeCharacter`（`IA_Attack` 鼠标左键光标地面落点，无命中回退前方 `300 cm`） | `BP_MazeCharacter`（可被角色子类 Override） | `AimWorldLocation (Vector)` | `bAttackStarted (Bool)` | 角色层可覆写主攻击入口；默认转交 `BPC_UnifiedAttack::RequestAttackAtLocation(AimWorldLocation)` | 已实现 |
| `Content/Maze/Blueprints/Components/BPC_RingMatchManager` | `ParticipantClasses`（可编辑 4 槽数组） | 编辑器配置 / `SpawnOrPlaceAtTag(SlotIndex)` | `BPC_RingMatchManager`（挂载于 `BP_MazeGameMode`） | 4 槽 `Class<Actor>`（默认 4× `BP_MazeCharacter`） | 按槽位生成对应角色子类 | 开局 4 个出生点按 `SlotIndex 0~3` 生成对应角色类；槽位为空或越界时安全回退至 `ParticipantClass` | 已实现 |
| `Content/Maze/Blueprints/Components/BPC_RingMatchManager` | `SubmitAttackHit` | `BPC_UnifiedAttack` | `BPC_RingMatchManager`（挂载于 `BP_MazeGameMode`） | `Attacker (Actor)`、`Victim (Actor)` | `bEliminationAccepted (Bool)` | 攻击命中上报入口；由调度层唯一校验 `Attacker`/`Victim` 均存活且 `Victim == Attacker.CurrentTarget`；通过后立即执行淘汰、重连闭环并判定终局（含 2 人互追决胜） | 已实现 |
| `Content/Maze/Blueprints/Components/BPC_RingMatchManager` | `QueryAliveParticipants` | UI、`BP_MazePlayerController`、`BP_MazeAIController` | `BPC_RingMatchManager` | 无 | `OutAliveActors (Array<Actor>)`、`OutAliveCount (Int)`、`bOutMatchActive (Bool)`、`OutWinner (Actor)` | Pure 只读查询当前存活列表、人数、对局状态与胜者 | 已实现 |
| `Content/Maze/Blueprints/Components/BPC_RingMatchManager` | `RequestRestartMatch` | `BP_MazePlayerController`（`R` 键）、结算 UI 按钮 | `BPC_RingMatchManager` | 无 | 无 | 读取当前关卡名并重新加载关卡 | 已实现 |
| `Content/Maze/Blueprints/Components/BPC_PreyTarget` | `TryKillByAttack` | `BPC_UnifiedAttack`、未来角色技能组件 | `BPC_PreyTarget`（挂载于 `BP_MazePrey`） | `Killer (Actor)` | `bKilled (Bool)` | 接收攻击命中，1 击必杀并向击杀者的 `BPC_GrowthProgress` 交付经验，隐藏禁碰停移动并广播 `OnPreyKilled` | 已实现 |
| `Content/Maze/Blueprints/Components/BPC_PreyTarget` | `RespawnAtLocation` | `BPC_PreyManager` | `BPC_PreyTarget` | `NewLocation (Vector)`、`NewRotation (Rotator)` | 无 | 接收巢穴调度器指令，在中央红框指定位姿重新显示、恢复碰撞与移动 | 已实现 |
| `Content/Maze/Blueprints/Components/BPC_GrowthProgress` | `AddExperience` | `BPC_PreyTarget` | `BPC_GrowthProgress`（挂载于角色） | `Amount (Int=1)` | `bLeveledUp (Bool)`、`OutNewLevel (Int)` | 累加刷野经验并按递增 `LevelThresholds` 重算等级与 `GrowthScale`，触发对应事件 | 已实现 |
| `Content/Maze/Blueprints/Components/BPC_GrowthProgress` | `GetGrowthState` | `BPC_UnifiedAttack`、`BP_MazeHUD`、未来角色技能组件 | `BPC_GrowthProgress` | 无 | `OutExperience (Int)`、`OutNextLevelThreshold (Int)`、`OutGrowthLevel (Int)`、`OutGrowthScale (Real)`、`bOutIsMaxLevel (Bool)` | Pure 只读查询当前发育数据与攻击/技能缩放倍率，作为未来差异化技能统一扩展口 | 已实现 |
| `Content/Maze/Blueprints/Components/BPC_PreyManager` | `SpawnMazePreys` | `BPC_PreyManager::BeginPlay` | `BPC_PreyManager`（挂载于 `BP_MazeGameMode`） | 无 | `OutSpawnedCount (Int)` | 定位中央红框巢穴（`Arena_ChaserSpawn`），唯一掌管分批出笼、上限维护与错峰重生队列 | 已实现 |

### 4.2 Event Dispatcher 注册表

| 事件名称 | 所属蓝图或组件 | 触发条件 | 参数 | 订阅方 | 绑定与解绑约定 | 状态 |
|---|---|---|---|---|---|---|
| `OnRelationChanged` | `BPC_ChaseParticipant` | 本角色收到 `SetRingRelation` 且目标或猎人发生变化时（含淘汰清零） | `NewTarget (Actor)`、`NewHunter (Actor)` | 所属 `BP_MazeAIController`、本地指示表现 | 仅监听自身组件事件，使 AI 与表现层零耦合于 GameMode | 已实现 |
| `OnRingUpdated` | `BPC_RingMatchManager` | 开局建环完成，或有人淘汰完成闭环重连后 | `AliveCount (Int)` | UI / HUD、需要刷新追逃目标的订阅者 | 订阅方在 `BeginPlay` / `Construct` 绑定，在 `EndPlay` / `Destruct` 解绑 | 已实现 |
| `OnParticipantEliminated` | `BPC_RingMatchManager` | 合法攻击导致某参与者被淘汰时 | `Victim (Actor)`、`Killer (Actor)`、`RemainingCount (Int)` | UI / HUD、音效/提示模块 | 同上，仅消费通知，不反向修改调度状态 | 已实现 |
| `OnMatchFinished` | `BPC_RingMatchManager` | 存活人数降至 1 人时 | `Winner (Actor)` | `BP_MazeGameMode`、结算 UI、控制器 | 触发终局冻结与结算展示；重开或销毁时解绑 | 已实现 |
| `OnAttackExecuted` | `BPC_UnifiedAttack` | 冷却通过并成功发起一次攻击时 | `Attacker (Actor)`、`bDidEliminate (Bool)` | 角色动画/特效/音效表现层 | 判定逻辑与表现层解耦；销毁时自动随组件释放 | 已实现 |
| `OnExperienceGained` | `BPC_GrowthProgress` | 角色击杀野怪并获得经验时 | `OwnerActor (Actor)`、`NewExperience (Int)`、`CurrentLevel (Int)` | UI / 音效 / 击杀反馈表现层 | 仅消费发育事件，不反向修改野怪或规则状态 | 已实现 |
| `OnGrowthLevelChanged` | `BPC_GrowthProgress` | 角色经验达到下一级递增阈值并升级时 | `OwnerActor (Actor)`、`NewLevel (Int)`、`NewGrowthScale (Real)` | 未来角色技能组件、升级特效/音效层 | 供橡皮人/犀牛等后续差异化技能直接监听强化 | 已实现 |
| `OnPreyKilled` | `BPC_PreyTarget` | 野怪被攻击击杀并进入隐藏禁碰状态时 | `PreyActor (Actor)`、`Killer (Actor)` | `BPC_PreyManager`（登记错峰重生队列） | 使野怪个体不感知红框巢穴位置，由 `BPC_PreyManager` 唯一调度复活出笼 | 已实现 |

---

## 5. 4 线并行协作与防冲突速查（封板基线）

> 核心双驱动玩法骨架（模块 1–6）与两处角色/技能扩展预留口（`BPC_PrimarySkillBase` + `RequestAttackAtLocation`、`ParticipantClasses[4]`）已在 `main` 分支封板并通过全量零报错/零警告验收。
> 后续量产与风格化内容划分为 **4 条低耦合并行工作线**，采用 **一工作线一独立功能分支** 并行推进、小步合入 `main` 的协作模式。

### 5.1 4 线职责划分与目录/分支边界

| 工作线 | 建议分支名 | 核心交付内容 | 独占写权限目录 | 主要对接黑盒接口 |
|---|---|---|---|---|
| **份 1：角色全链路线**（3D 资产管线 + 4 角色差异化技能） | `feat/characters` | 4 名差异化角色的完整资产链（概念→3D 模型/拓扑/材质贴图→骨骼绑定/动画重定向→引擎导入）及各自差异化技能（如橡皮人定向伸手、犀牛砸地范围冲击等），以 `BP_MazeCharacter` 子类与 `BPC_PrimarySkillBase` 子类交付 | `Content/Maze/Blueprints/Characters/`<br>`Content/Maze/Characters/`<br>（可按需在 `Animations/` 下新增角色专属动画子目录） | 继承 `BP_MazeCharacter` 与 `BPC_PrimarySkillBase`（Override `ExecuteSkillAtLocation`）；只读 `BPC_GrowthProgress::GetGrowthState`；命中后调用 `BPC_RingMatchManager::SubmitAttackHit` 与 `BPC_PreyTarget::TryKillByAttack` |
| **份 2：AI 策略与野怪生态线**（AI 决策 + 野怪 3D 资产与行为） | `feat/ai-prey` | 3 名 AI 的追逃与刷野权衡策略升级、三性格差异强化、可选捷径寻路；逃跑野怪的 3D 模型/材质/动作/受惊表现与生态数值调优（漫游/逃跑/刷怪节奏） | `Content/Maze/AI/`<br>`Content/Maze/Prey/`<br>`Content/Maze/Blueprints/BP_MazePrey`（可替换为正式野怪模型与动画） | 只读 `BPC_ChaseParticipant::GetParticipantState`、`BPC_RingMatchManager::QueryAliveParticipants`、`BPC_GrowthProgress::GetGrowthState`；出击统一调用 `BPC_UnifiedAttack::RequestAttackAtLocation` |
| **份 3：场景美术与风格化线**（关卡视觉、材质、灯光与氛围） | `feat/scene-art` | `L_Maze` 灰盒的场景风格化升级：地面、高墙、80 cm 跳跃矮墙、140 cm 下蹲横梁与中央红框巢穴的美术模型/材质/光照/后期氛围打磨 | `Content/Maze/Environment/`<br>`Content/Maze/Materials/`（场景类材质）<br>`Content/Maze/Maps/L_Maze.umap`（**唯一允许保存关卡的分支**） | 严守第 5.3 节 `L_Maze` 逻辑锚点红线，视觉美化与碰撞通道分离，确保普通走廊 NavMesh 全连通 |
| **份 4：UI 流程与视听反馈线**（HUD / 菜单 + 音效 / 特效 / 打击反馈） | `feat/ui-audio` | 开始界面、暂停/选角或说明页、游戏内 HUD 美化（追猎环条、发育经验条、观战提示、终局结算卡）、脚下指示光圈升级，以及攻击/击杀/升级/逃跑等全套 SFX/BGM 与 Niagara VFX | `Content/Maze/UI/`<br>`Content/Maze/Audio/`<br>`Content/Maze/VFX/`<br>`Content/Maze/Materials/`（指示光圈类材质 `M_TargetRing` / `MI_Ring*`） | 只读 `QueryAliveParticipants`、`GetParticipantState`、`GetGrowthState`；订阅 8 个既有 Event Dispatcher（`OnRingUpdated`、`OnParticipantEliminated`、`OnMatchFinished`、`OnAttackExecuted`、`OnExperienceGained`、`OnGrowthLevelChanged`、`OnPreyKilled`、`OnRelationChanged`）；重开调用 `RequestRestartMatch` |

### 5.2 共享核心骨架只读红线（防二进制冲突）

UE5 的 `.uasset` / `.umap` 为二进制文件，无法自动文本合并。并行开发期间，以下 **核心共享基类与配置文件为只读区**，任何功能分支禁止顺手修改并提交（确需调整时，先在群内同步并在 `main` 统一变更后再通知全员 `pull`）：

- **核心蓝图基类**：`BP_MazeGameMode`、`BP_MazeCharacter`（基类）、`BP_MazePlayerController`、`BPC_RingMatchManager`、`BPC_ChaseParticipant`、`BPC_UnifiedAttack`、`BPC_PrimarySkillBase`、`BPC_GrowthProgress`、`BPC_PreyManager`、`BPC_PreyTarget`、`BP_MazeHUD`（仅份 4 独占，其余线勿改）。
- **输入与全局配置**：`Content/Maze/Input/IMC_Maze`、`IA_*`、`Config/DefaultEngine.ini`、`Config/DefaultInput.ini`、`Maze_Chase.uproject`。
- **联调挂接时机**：份 1 完成角色子类（如 `BP_MazeCharacter_01~04`）合入 `main` 后，由主干统一将 4 个子类填入 `BPC_RingMatchManager.ParticipantClasses[0..3]`，无需份 1 在自己分支改写 `BPC_RingMatchManager`。

### 5.3 `L_Maze.umap` 逻辑锚点保护清单（份 3 必读）

场景美术加工**严禁删除、重命名或修改以下逻辑 Actor 及其 Actor Tag**：

| 大纲路径 / Actor 名称 | 必须保留的 Tag / 配置 | 归属系统与后果 |
|---|---|---|
| `Maze/Gameplay/SpawnPoints/Maze_Spawn_01` ~ `04` | `MazeSpawn` + `Spawn_1` ~ `Spawn_4` | `BPC_RingMatchManager` 依赖此 Tag 定位 4 人开局出生与朝向；删除或改 Tag 将导致角色叠加在原点 |
| `Maze/Gameplay/Arena_ChaserSpawn` | 保持位于中央红框巢穴中心附近，上方开口保持畅通 | `BPC_PreyManager` 依赖其坐标作为野怪出笼与重生巢穴 |
| `Maze/Navigation/Arena_NavMeshBounds` + `RecastNavMesh` | `AgentHeight=180`、`AgentRadius=35`、`StepHeight=35`、`RuntimeGeneration=Dynamic`、`ForceRebuildOnLoad=True` | 负责 AI 与野怪全走廊寻路；美术替换模型后请按 `P` 键确认绿色 NavMesh 覆盖全部普通走廊，且不穿过矮墙与低梁 |
| `Maze/Camera/Arena_FixedIsometricCamera` | 固定正交俯视 55°、画幅覆盖全场 | 避免高墙顶部装饰件遮挡下方通道或角色头顶可读性 |
| 障碍碰撞净空 | 高墙不可越、2 处跳跃矮墙高 `80 cm`、2 处下蹲横梁净空 `140 cm` | 视觉美术模型可关闭复杂碰撞，沿用原灰盒或简化阻挡盒保证跳跃/下蹲手感稳定 |

### 5.4 差异化角色与自定义技能标准接入步骤（零改基类）

1. 在 `Content/Maze/Blueprints/Characters/` 下右键 `BP_MazeCharacter` → **Create Child Blueprint Class**（如 `BP_MazeCharacter_Rubber`）。
2. 在子类中替换骨骼网格体、动画蓝图与材质（注意：若不希望开局被 4 色原型材质覆盖，后续可在主干开关配置或在自定义角色上使用独立展示逻辑）。
3. 在 `Content/Maze/Blueprints/Characters/` 下右键 `BPC_PrimarySkillBase` → **Create Child Blueprint Class**（如 `BPC_Skill_RubberArm`）：
   - Override **`ExecuteSkillAtLocation(AimWorldLocation) -> bAttackStarted`**；
   - 内部通过 `GetOwner() -> GetComponentByClass(BPC_GrowthProgress) -> GetGrowthState()` 读取 `OutGrowthLevel` / `OutGrowthScale` 缩放技能距离或范围；
   - 技能命中参与者时调用 `GetGameMode -> GetComponentByClass(BPC_RingMatchManager) -> SubmitAttackHit(GetOwner(), HitActor)`；
   - 技能命中野怪时调用 `HitActor -> GetComponentByClass(BPC_PreyTarget) -> TryKillByAttack(GetOwner())`。
4. 将 `BPC_Skill_RubberArm` 添加挂载到 `BP_MazeCharacter_Rubber` 上：
   - 无需改任何基类代码，**玩家鼠标左键点击地面**与 **AI 追近出击**都会自动把 `AimWorldLocation` 路由进 `ExecuteSkillAtLocation`，并自带阵亡观战防误触保护。

### 5.5 Git / Git LFS 协作纪律

1. 仓库根目录已配置标准 UE5 `.gitignore`（自动忽略 `Saved/`、`Intermediate/`、`DerivedDataCache/`、`Binaries/` 等）与 `.gitattributes`（`.uasset`、`.umap`、3D 模型、贴图、音视频均走 Git LFS）。
2. 每位成员首次拉取仓库前务必执行一次 `git lfs install`，确认大文件以 LFS 指针管理而非直接塞爆 Git 历史。
3. 采用 **短周期小步合入**：每完成一个可独立验收的小里程碑（建议每 2–3 天）即提交 PR 合入 `main`；合入前务必先同步最新 `main`，在 UE 5.8 编辑器中打开 `L_Maze` 试玩一局并确认修改过的蓝图均 **0 Error / 0 Warning**。
4. 切勿在编辑器仍打开并锁定资产时强制切换 Git 分支，避免 `.uasset` 损坏或缓存不同步。

### 5.6 份 3 实现记录——冥界风格场景

- **状态**：当前可试玩的 `L_Maze` 美术版本为冥河王座厅，使用 UE 5.8.4 在 `feat/scene-art` 上制作。
- **已确认需求**：按已讨论的希腊冥界概念美化现有迷宫，并在 Camera/Gameplay 等既有分类旁单独管理新增美术。
- **资产路径**：`Content/Maze/Environment/Underworld/{Meshes,Materials,Textures,Blueprints}/`；原始贴图位于 `SourceArt/Environment/Underworld/T_UnderworldStone.png`。
- **关卡大纲根目录**：`Maze/StylizedEnvironment/`。内部包括 `Architecture/{WallBacking,StoneCourses,Coping,GoldInlay,Pilasters,Friezes}`、`Floor`、`FloorDetails`、`Altar`、`Traversal/{JumpHurdles,CrouchGates}`、`Perimeter/{Foundation,Columns,Banners,GuardianReliefs}`、`Props/Braziers`、`Lighting`、`Atmosphere/{DistantColumns,RockSilhouettes}`。
- **已实现表现**：错缝砌石、倒角压顶、青铜/金色折线镶边、不同长度的大石板、暗红祭坛、暖铜色跳跃障碍、铜绿下蹲门框、外侧立柱、缺口布幔、守护者浮雕、四处带摆动与明暗变化的灵火火盆及周边深渊。第二轮加入破损压顶、壁柱和浮雕，淡化地板接缝，以暖光突出分层祭坛和召唤印，并补上外墙下方的层叠地基。
- **复用资源**：9 个静态模型、3 个参数化母材质、24 个材质实例、1 张贴图、`BP_UnderworldInstances`。该表现 Actor 通过 `VisualInstances` 实例网格组件组织模型，没有玩法事件逻辑。1,609 个模型实例归为 68 组，另有 8 盏点光源，共 76 个美术 Actor。
- **受保护玩法边界**：原有 201 个 Actor 的变换、Tag、文件夹路径、模型引用和碰撞模式均保留。`Maze/Geometry` 下原模型关闭显示，但继续承担原碰撞；新增美术无碰撞且不参与导航。跳跃障碍维持 80 cm，下蹲净空维持 140 cm。相机、出生锚点、出怪开口、追猎规则、输入、角色、AI 与全局配置未改。隐藏两个原型出生点文字；仅按美术效果调整既有太阳/环境光颜色与强度，不移动灯光 Actor。
- **贴图来源**：使用内置 ImageGen 工具生成。最终提示要点：无缝中性蓝灰/紫灰手绘石材底色，大块笔触矿物色差、少量细裂缝、均匀照明，不含砖缝、图案、透视或文字。各类材质通过参数为同一源贴图着色；概念图没有作为背景贴进游戏。
- **初版验收结果**：保存并重新载入后 76 个美术 Actor、1,609 个实例完整保留；原 Actor 对照未发现变换/Tag/文件夹/模型/碰撞变化；四个出生点均能投射至导航，四组相邻追猎槽位之间的普通走廊路径均完整。PIE 采样确认三名 AI 移动、野怪出笼与移动、存活人数从 4 人降至唯一胜者，采样期间无导航 building/locked 状态。已按原固定相机构图检查实际引擎渲染。
- **已知限制**：原有 `BP_MazeAIController` 淘汰切换时读取空目标的错误仍待单独修复；本次美术修改未处理该玩法问题。尚未验证独立打包，也不作帧率保证。
- **细节补充**：`Maze/StylizedEnvironment/SetDressing/{AltarApron,AltarVessels,PassageInlays,PerimeterSupports}` 复用现有石材、暗红石材和青铜资产。此轮在 12 个 Actor 内加入 87 个装饰实例，场景合计 80 组模型、1,696 个实例及 8 盏点光源。
- **水仙花平原风格**：`Maze/StylizedEnvironment/Asphodel/{LavaLake,LeftBank,RightBank,FrontShore}` 收纳流动自发光熔岩、断层岩台、碎石堆、残柱、陶器供品和两侧的四座新火盆。新增 215 个模型实例，分为 47 组，并配有四盏新点光源。`Content/Maze/Environment/Asphodel/Materials/` 的材质覆盖使用玄武岩与灰褐铺石配色，复用 Underworld 的模型及母材质。熔岩和其他装饰模型均关闭碰撞及导航影响。
- **冥河王座厅风格**：`Maze/StylizedEnvironment/ThroneRoom/` 下包含青绿墙裙、青铜镶边、角柱、风格化河面、两侧装饰和祭坛照明。此轮覆盖现有美术外壳的配色，并隐藏旧熔岩与火山装饰，地形继续使用原有碰撞几何。初版新增 72 组模型和 6 盏点光源。外缘整理后，河面、深渊背景和外侧彩色补光均已隐藏，迷宫由两座贴墙火盆石台和下移的四根角柱收边。`ThroneRoom/Background/` 补充下沉石基、后部岩壁和两侧碎石。背景复用已有模型，关闭碰撞及导航影响。
- **建筑细化**：`ThroneRoom/ArchitecturalDetails/` 中的 `FrontWall` 收纳前墙檐口、壁柱和圆形浮雕，`Landmarks` 收纳断柱门框、双火盆、陶瓮壁龛和浮雕柱，`Altar` 收纳祭坛浮雕、供品基座及地面镶边。新增装饰复用现有模型和材质，并关闭碰撞及导航影响。
- **铺地与遗迹打磨**：`ThroneRoom/Finishing/` 按 `FloorZones`、`SideRuins`、`Wear` 和 `AccentLighting` 整理四区铺地、半拱门与倒柱、阶梯柱廊、碎石陶片和四盏暖色补光。装饰复用项目既有资产，关闭碰撞及导航影响。
- **第三方资产署名**：Stay Retro，[Ancient Greek Throne Room – Stylized 3D Environment Pack 免费试用包](https://stay-retro.itch.io/ancient-greek-throne-room-stylized-3d-environment-pack)，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。使用了挂旗、闭合宝箱和 Trim Sheet 3 贴图。模型在关卡中重新摆放和缩放，贴图用于新建的 Unreal 材质。其余网格复用项目既有资源。
- **Editor 检查方法**：打开 `L_Maze`，展开 `Maze/StylizedEnvironment`，等待导航完成后 Play。通过 `VisualInstances` 编辑归组美术。不得删除隐藏的原碰撞几何；以后调整布局时须同步移动碰撞与美术实例。

### 5.7 角色 02 — 爱琴灵狐斥候

- `Content/Maze/Characters/02_WindFox/` 按 `Meshes`、`Materials`、`Animations`、`Blueprints` 存放资产。`BP_Warden_WindFox` 继承 `BP_MazeCharacter`，挂载继承自 `BPC_PrimarySkillBase` 的 `BPC_Skill_WindDash`。
- 普通步行使用 Meshy 的 `Walking`，攻击蒙太奇 `AM_Fox_WindDash` 使用去除骨盆水平位移的 `slide_light`。待机、跑步、冲刺、跳跃和下蹲使用灵狐骨骼。移动混合空间在速度为零时采样灵狐的站立待机动画，已在实景试玩中确认双臂自然下垂、步行播放正常，并在停止移动后回到待机。倒地动作留待后续阶段。
- 玩家和 AI 共用 `RequestAttackAtLocation`。风之突进在 0.40 秒内通过角色胶囊体执行扫掠位移，基础距离 380 cm，冷却 0.95 秒。成长会增加突进距离及命中半径，上限分别为 700 cm 和 130 cm。技能沿实际移动路径搜寻角色，再通过已有的防穿墙、追猎和野怪接口结算。
- `L_Maze` 实景测试中，空地实测 380 cm，撞墙提前停止，1.12 倍成长实测 425.6 cm。已验证合法追猎目标淘汰、非目标存活、野怪发放经验，以及基础角色继承后的模型、蒙太奇和位移。盘羊可以继承突进，但其现有 `MorphMeshRef` 为空，继承时外观仍是盘羊。
- 审阅时，在原工程目录的 `feat/wardens` 分支打开 `Maze_Chase.uproject`，直接点击 Play。该分支为试玩将 GameMode 的玩家角色设为灵狐。灵狐模型和七段动画已统一按厘米重新导入，`L_Maze` 的实际渲染验证了约 170 cm 的模型高度、角色材质和出生时的可见性。
- 风之突进特效位于 `02_WindFox/VFX/`。`BP_VFX_FoxWindMark` 使用 `M_VFX_FoxWind` 绘制起手风纹、前缘风刃、短拖尾和收势碎风。风纹暗边、主色和亮边可以在材质参数中调整。
- 技能在起手、胶囊体扫掠完成和停止时更新表现。拖尾按实际路程生成，每段各自按寿命清理。撞墙时前缘风刃立即结束，剩余碎风从实际停止位置向身后消散。
- 风刃在冲出的约 0.1 秒内迎来亮度和高度峰值。细分网格让材质能把两翼从地面掀起。亮边回落时，两条拖尾以不同节奏抬升、分开并撕成短段。
- 风狐掠影在突进第一拍展开折纸狐首。错高的尖耳和瓷白亮边形成剪影，三片亮屑在起步时飞散。狐首从中线分开后接入一高一低的风带，时序继续由同一套材质时间参数驱动。

### 5.8 角色 03 — 曜金日晷圣使素材导入

- 角色模型和 66 骨骼的骨架按厘米导入 `Content/Maze/Characters/03_AstrolabeHerald/Meshes/`。`MI_Herald_LC` 将 Meshy 底色贴图接入共享的 Ligne Claire 材质。
- 导入待机 Idle_9、步行 Walking、跑步 Running、前倾冲刺 Lean_Forward_Sprint_inplace、跳跃 Regular_Jump、下蹲移动 Cautious_Crouch_Walk_Forward_inplace 和主施法 mage_soell_cast_3。主施法生成 `AS_Herald_SolarCast` 与 `AM_Herald_SolarCast`，总长约 0.667 秒，源动作第 31 帧对应 0.20 秒的推掌。
- 备用施法与倒地动作保存在原始 FBX 中。这轮交付供角色蓝图与技能蓝图使用的素材。
- `BP_Warden_AstrolabeHerald` 使用 `ABP_AstrolabeHerald` 和 `BS_Herald_Locomotion` 接入基础移动。日耀光束播放施法蒙太奇，前摇 0.20 秒，冷却 1.15 秒。基础射程 560 cm，由 WorldStatic 射线截断，基础命中半径为 55 cm。候选目标沿实际射程扫掠，再由共享遮挡与追猎规则结算。
- 圣使首次可试玩时的分支阵容为玩家圣使、二号灵狐、三四号盘羊。`SpawnOrPlaceAtTag` 的两条角色类查找路径都读取实际槽号。

### 5.9 参赛角色模型显示比例

- 盘羊、灵狐和圣使在各自蓝图中将可见 `Mesh` 的三轴缩放设为 `1.2`，以碰撞胶囊底部为基准校正模型的 Z 偏移。Actor 缩放、移动胶囊和正交镜头构图沿用原设置。

### 5.10 圣使光束特效与技能成长

- `BP_VFX_HeraldSolarMark` 和 `M_VFX_HeraldSolar` 位于 `Content/Maze/Characters/03_AstrolabeHerald/VFX/`。技能启动 0.20 秒前摇时生成收拢的日晷。WorldStatic 检测完成后，在判定目标前把最终起点、终点和墙面法线交给视觉函数。交叉光束平面、贴地余光与沿墙面法线朝通道散开的碎片共用定时自发光材质。特效使用无碰撞网格并自动销毁。
- 两个技能都读取当前六级 `BPC_GrowthProgress` 曲线 `1.00 / 1.12 / 1.28 / 1.50 / 1.80 / 2.20`。灵狐突进距离为 `min(380 × GrowthScale, 700)` cm，扫掠半径为 `min(70 × GrowthScale, 130)` cm，拖尾跟随实际经过的路线。圣使基础射程为 `560 × GrowthScale` cm，扫掠半径为 `55 × sqrt(GrowthScale)` cm。光束长度使用墙体截断后的实际射程，蓄光日晷随 `sqrt(GrowthScale)` 放大。

### 5.11 角色 04 — 烟熏紫圆盘笠机关师可试玩

- 机关师资产位于 `Content/Maze/Characters/04_DiscArchitect/`。独立的 36 骨骼骨架用于待机、步行、跑步、冲刺、跳跃、蹲走和 0.60 秒施法蒙太奇。施法截取 `Right_Hand_Sword_Slash` 的第一段扫手；备用步行和倒地动作保留在源 FBX。
- `BP_Warden_DiscArchitect` 继承通用移动，模型比例为 1.2×。`BPC_Skill_HourglassRift` 将鼠标落点限制在 `520 × GrowthScale` cm 内，投影到适合通行高度的地面，0.35 秒后在 `155 × GrowthScale` cm 半径内按通用追猎和野怪规则结算，冷却 1.15 秒。引爆时锁定当前猎物，避免同一次爆炸在猎物重连后连续淘汰新目标。施法动作和玩法判定独立于特效 Actor。
- `BP_MazeGameMode` 的当前试玩阵容为一号玩家机关师，二号灵狐，三号圣使，四号盘羊。

### 5.12 沙漏符阵特效

- `BP_VFX_ArchitectRiftMark` 和 `M_VFX_ArchitectRift` 位于 `Content/Maze/Characters/04_DiscArchitect/VFX/`。施法成功后在 `LastRiftPoint` 生成紫色外圈、向内收拢的沙漏和逐段熄灭的金色刻度。预警时长读取 0.35 秒引爆定时，外圈边沿对应本次 `LastRiftRadius`。
- `DetonateHourglassRift` 确认施法者存活后，在结算时点触发地面坍缩、向外飞散的碎片和交叉光柱。材质绘制时间变化，特效 Actor 使用无碰撞网格并在淡出后自动销毁。

### 5.13 测试分支调参

- 四套跳跃动作统一到约 1.0 秒的物理腾空节奏。骨盆只保留少量动作压缩，垂直轨迹由角色移动组件提供。通用起跳速度仍为 500 cm/s，重力沿用原值。 验收导入后的跳跃时，逐位检查最高点的头到骨盆距离、脚部离地高度，并确认落地后恢复待机。
- 机关师的 `RiftDetonationDelay` 将符阵爆炸和预警材质同步到 0.55 秒，射程、半径和冷却沿用现有参数。
- 盘羊砸地判定提前到 0.38 秒，预警和蒙太奇同步。冲击波在现有范围内允许隔墙命中，玩家仍由环形追猎规则判定。
- 疾风突刺在实际位移阶段获得受击保护，由环形追猎统一判定入口检查。正常结束、撞墙和中断都会解除保护，右键继承的疾风突刺沿用同一条路径。

### 5.14 配乐与等级卡片整合

- 整合分支以 `test/project-tuning` 为基础。`BP_MazeHUD` 沿用四角色选人、冲刺能量条和继承技能提示。
- 等级卡片将 UI 分支的左下角布局、金色经验文本和进度条适配到当前 HUD。每次绘制从当前操控角色的 `BPC_GrowthProgress::GetGrowthState` 读取等级、经验、下一级阈值及满级状态。
- 循环配乐 `BGM_MazePulse` 来自 UI PR #3（提交 `4a6e789`）。HUD 在开局启动一次，在销毁时停止。重开回到选人，下一局重新启动一份配乐。

### 5.15 追猎条与底部 HUD

- `Content/Maze/UI/WBP_MazeChaseStrip.uasset` 复用 UI 分支原版 `ChaseStrip` 的设计器控件，显示剩余人数和追猎顺序。`BP_MazeHUD` 在开局时创建控件，从环形管理组件读取当前参与者编号，在 HUD 销毁时移除控件。
- 三人或四人时，在末尾重复当前顺序的首位编号，体现追猎闭环。两人时使用双向箭头表示互相追猎。
- 能量条和继承的右键技能共用一张卡片，位于左下经验卡右侧。两张卡片同高并按相同比例随视口缩放。HUD 从当前操控角色的 `BPC_SprintEnergy` 和 `BPC_SkillInheritance` 读取状态。

### 5.16 对手 AI 与灵体野怪整合

- `Content/Maze/AI/BP_MazeAIController.uasset` 采用 AI PR #5（提交 `7db00be`）的版本。控制器轮换 AI 性格，在追猎、躲避、吃豆和狩猎野怪之间权衡，追猎与躲避时可使用 `L_Maze` 的两处下蹲横梁和两处跳跃矮墙。
- `BP_PreyAIController` 负责让野怪从巢穴的四个出口分散，并处理漫游和受惊逃跑。`BP_MazePrey` 从 `Content/Maze/Prey/` 下的三套灵体外观中选择。
