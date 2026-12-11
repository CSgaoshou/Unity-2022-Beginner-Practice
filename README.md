# Unity 2022 Beginner Practice

一个基于 **Unity 2022.3 LTS** 开发的 **2D 横版动作游戏（Action Platformer）** 初学者练习项目，包含有限状态机（FSM）、技能系统、敌人 AI、视差背景、基础 UI 与多场景切换等核心模块。

> ⚠️ **资源与版权提示**
> - 本项目原使用的 **Player 角色精灵图片** 为付费资源（原作者：[merakintsugi - Platformer Character Pack](https://merakintsugi.itch.io/platformer-character-pack)），为尊重版权，**已从本仓库及提交历史中彻底移除 `Assets/Graphics/player/`**。
> - 直接打开工程后，玩家动画（`Assets/Animation/Player/`）将缺失对应精灵引用；如需完整视觉效果，请自行前往原作者页面购买导入，或替换为其他 2D 角色精灵并重新绑定动画帧。
> - 仓库内其余免费环境、敌人及 UI 素材请遵循原作者的许可协议。

---

## 核心特性

### 游戏场景
- **`start.unity`**：主菜单界面，支持进入故事模式、无尽模式或退出游戏。
- **`Story Mode.unity`**：故事模式关卡，包含传送门（`Teleporter`）与关卡出口（`LevelExit`）。
- **`Endless Mode.unity`**：无尽刷怪模式，搭配敌人生成器（`EnemySpawner`）持续战斗。

### 玩家系统（状态机驱动）
位于 `Assets/scripts/Player/`，通过 `PlayerStateMachine` 管理角色状态：
- 基础移动与跳跃：待机（`Idle`）、移动（`Move`）、跳跃（`Jump`）、滞空（`Air`）
- 墙壁交互：滑墙（`WallSlide`）、蹬墙跳（`WallJump`）
- 战斗与机动：冲刺（`Dash`）、普通连击（`PrimaryAttack`）、格挡反击（`CounterAttack`）、死亡与坠落判定（`Dead`，死亡后自动返回主菜单）

### 技能与敌人系统
- **技能系统**（`Assets/scripts/Skill/`）：由 `SkillManager` 统一管理，包含冲刺技能（`DashSkill`）与分身技能（`CloneSkill` + `Assets/prefab/Clone.prefab`）。
- **敌人 AI**（`Assets/scripts/Enemy/`）：基于独立状态机（`EnemyStateMachine`）实现的骷髅敌人（`EnemySkeleton`），支持巡逻、发现玩家进入战斗、攻击、受击硬直（`Stunned`）与死亡状态。
- **辅助系统**：角色属性与伤害计算（`CharacterStats`、`Stat`）、头顶血条（`HealthBarUI`）、受击闪烁特效（`EntityFX`）、视差滚动背景（`ParallaxBackground`）、相机跟随（`CameraFollow`）以及暂停菜单（`PauseMenu`）。

---

## 操作说明

| 操作 | 按键 |
| --- | --- |
| 左右移动 | `A` / `D` 或 `←` / `→` |
| 跳跃 / 蹬墙跳 | `Space` |
| 冲刺 | `Left Shift` |
| 普通攻击 | `鼠标左键` |
| 格挡反击 | `鼠标右键` |
| 暂停 / 继续 | `Esc` |

---

## 目录结构

```text
Assets/
├── Animation/       # 角色与敌人动画片段及 Animator 控制器
├── Graphics/        # 2D 精灵与场景素材（Enemy、Final；已移除付费 player 目录）
├── Materials/       # 材质资源
├── Scenes/          # 游戏场景（start、Story Mode、Endless Mode）
├── Tile Palette/    # Tilemap 瓦片调色板
├── prefab/          # 预制体（Clone、Enemy_Skeleton）
└── scripts/         # C# 核心脚本
    ├── Player/      # 玩家控制与状态机
    ├── Enemy/       # 敌人基类与 Skeleton 状态机
    └── Skill/       # 技能管理器与具体技能实现
```

---

## 运行环境与使用步骤

- **Unity 版本**：`2022.3.62f3`（建议使用 Unity 2022.3 LTS）
- **主要内置包**：2D Feature、UGUI、TextMeshPro、Timeline

### 本地打开方式
1. 克隆本仓库到本地：
   ```bash
   git clone https://github.com/CSgaoshou/Unity-2022-Beginner-Practice.git
   ```
2. 使用 **Unity Hub** 添加该项目，并以 **Unity 2022.3 LTS** 打开（首次打开会自动生成 `Library/` 缓存）。
3. 为玩家角色补充你自己的精灵素材（可选，若不补充不影响代码与场景结构学习）。
4. 打开 `Assets/Scenes/start.unity` 并点击 Play 运行（请确认 `start`、`Story Mode`、`Endless Mode` 均已包含在 `File -> Build Settings` 中）。
