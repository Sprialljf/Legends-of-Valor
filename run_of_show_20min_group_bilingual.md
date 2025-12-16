# 20 分钟小组演讲跑场脚本（中英对照）
# 20‑Minute Group Run‑of‑Show (Bilingual)

> 目标 / Goal
> - 在 20:00 内完成：项目概述 + 架构亮点 + 核心 Demo + 每人贡献 + Q&A。
> - **强制预留 Q&A**，否则教授/TA 常会追问导致超时。

---

## 版本 A（推荐）：15 分钟讲 + 5 分钟问 / Version A (recommended): 15 min talk + 5 min Q&A

### 0:00–1:00 开场与分工 / Opening & speaker map
【中文（主持人）】
大家好，我们是第 X 组。今天 20 分钟内我们会按“概述→架构→Demo→个人贡献→Q&A”的顺序展示。

[EN (Host)]
Hi, we are Group X. In this 20‑minute slot, we’ll present: overview → architecture → demo → contributions → Q&A.


### 1:00–2:30 项目一句话与胜负条件 / One‑sentence & win/lose
【中文】
这是一个三路 MOBA 风格的回合制策略游戏：英雄推进到怪物基地赢；怪物推进到英雄基地输。

[EN]
This is a three‑lane, MOBA‑style turn‑based strategy game: heroes win by reaching the monster nexus; monsters win by reaching the hero nexus.


### 2:30–5:30 架构总览（Hexagonal + 模式）/ Architecture overview
【中文】
- Hexagonal：engine 只依赖 view 的 ports 接口；console 是 adapter。
- Command：英雄动作统一为命令对象。
- State：回合循环分阶段。
- Strategy：怪物 AI 可插拔（含 BFS 寻路）。
- Template Method：战斗流程骨架统一。

[EN]
- Hexagonal: engine depends on view ports; console is an adapter.
- Command: hero actions as commands.
- State: phase-based loop.
- Strategy: pluggable monster AI (BFS pathfinding).
- Template Method: unified combat skeleton.


### 5:30–8:00 快速 Demo（地图/回合/一次战斗）/ Quick demo (map/turn/combat)
【中文】
演示地图三路、墙体、障碍物、英雄/怪物标识，走一回合输入一次指令并触发一次战斗反馈。

[EN]
Show the 3‑lane map, walls, obstacles, entity labels, then execute one hero command and show one combat feedback.


### 8:00–13:30 个人贡献（重点讲“实现 + 设计点 + 文件定位”）/ Member contributions
> 建议每人 2–3 分钟。若 3 人小组，则 2:00 + 2:00 + 3:30 或 2:30 + 2:30 + 2:30。
> If 3 speakers: keep each to ~2–3 minutes.

#### 你的段落（JinFeng Li）建议 4–5 分钟 / Your segment (JinFeng Li) target 4–5 min
【中文（你）】
我主要负责玩家成长与交互闭环：
1) 施法（CastSpellCommand / SpellCastProcessor）
2) 喝药（UsePotionCommand，含 smart validation）
3) 市场初版（MarketCommand + 复用 MarketService）
4) 障碍物系统（ValorMap 两阶段放置 + RemoveObstacleCommand）
5) 存档读档（SaveLoadService / GameState / GameStateRestorer）

我会强调两点设计：
- 用 Command 把动作封装，新增动作只需实现接口并注册；
- 用 DTO 快照（GameState）做持久化，避免直接序列化复杂对象图。

[EN (You)]
My work completes the player progression & interaction loop:
1) Spell casting (CastSpellCommand / SpellCastProcessor)
2) Potion usage (UsePotionCommand with smart validation)
3) Initial market design (MarketCommand + reused MarketService)
4) Obstacles (two‑pass placement in ValorMap + RemoveObstacleCommand)
5) Save/load (SaveLoadService / GameState / GameStateRestorer)

Two key design points:
- Command encapsulates actions; adding a new action is just implementing and registering an interface.
- DTO snapshot (GameState) for persistence avoids serializing complex object graphs.

（可在屏幕上快速点开这些文件展示结构 / you can briefly open these files on screen）
- src/legends/valor/engine/commands/CastSpellCommand.java
- src/legends/valor/engine/commands/UsePotionCommand.java
- src/legends/valor/engine/commands/MarketCommand.java
- src/legends/valor/models/map/ValorMap.java
- src/legends/valor/engine/save/SaveLoadService.java


### 13:30–15:00 “你负责模块”Mini‑Demo / Mini demo of your modules
【中文】
按顺序演示：
- C 施法（选择法术→目标→伤害/减益）；
- P 喝药（展示 smart validation）；
- M 市场（买/卖与校验提示）；
- V 存档（回主菜单 Load 验证恢复）。

[EN]
Demo order:
- C cast spell (select → target → damage/debuff)
- P use potion (show smart validation)
- M market (buy/sell + validations)
- V save (then load from menu to verify restore)


### 15:00–20:00 Q&A（预留 5 分钟）/ Q&A (reserve 5 minutes)
【中文】
建议由主持人先收问题，再把问题分配给最熟悉模块的人回答；你重点负责 Spell/Potion/Market/Obstacle/SaveLoad 相关问题。

[EN]
The host collects questions and routes them to the most relevant speaker; you answer Spell/Potion/Market/Obstacle/SaveLoad questions.

---

## 版本 B（更保守）：12 分钟讲 + 8 分钟问 / Version B (more conservative): 12 min talk + 8 min Q&A
【中文】
如果 TA/教授喜欢深问设计细节，建议把 Demo 缩短到 2 分钟，把更多时间留给 Q&A。

[EN]
If the instructor tends to ask deep design questions, shorten the demo and reserve more Q&A time.
