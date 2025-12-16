# Legends of Valor — Presentation Script (JinFeng Li / lijingfeng)
# 《Legends of Valor》展示演讲稿（李金峰 / lijingfeng）

> 说明 / Note
> - 本稿件基于项目根目录 readme.md 中的 “Key Contributions by Feature → JinFeng Li” 条目撰写，并对照源码定位到关键实现文件。
> - 演讲稿为“可直接朗读”的口吻；你可按个人段落 4–6 分钟（适配小组 20 分钟总时长）或更长版本自行删减。

---

## 适配小组 20 分钟的建议分配 / Suggested split for a 20‑minute group slot

【中文】
由于你们每组“演讲 + 提问”总计 20 分钟，建议把你的部分控制在 **4–6 分钟**，把更多时间留给整体架构与 Demo，并确保最后至少 **5 分钟 Q&A**。

一个常见可行的时间轴示例：
1) 0:00–1:30 开场 + 游戏一句话概述
2) 1:30–4:00 架构总览（Hexagonal + 设计模式）
3) 4:00–6:00 核心玩法/地图/回合循环快速 Demo（或讲解 + 截图）
4) 6:00–12:00 个人贡献分段（每人 2–3 分钟；你建议 4–6 分钟，其他同学相应缩短）
5) 12:00–15:00 “你负责模块”现场 Demo（施法/喝药/市场/存档）
6) 15:00–20:00 Q&A（至少 5 分钟，留 1 分钟 buffer）

[EN]
Since your group slot is 20 minutes total (presentation + questions), I recommend keeping your personal segment to **4–6 minutes**, leaving enough time for architecture + demo, and reserving at least **5 minutes for Q&A**.

A practical timeline example:
1) 0:00–1:30 Opening + one‑sentence overview
2) 1:30–4:00 Architecture overview (Hexagonal + patterns)
3) 4:00–6:00 Quick gameplay/map/loop demo (or explanation + screenshots)
4) 6:00–12:00 Member contributions (2–3 min each; you take 4–6 min, others adjust)
5) 12:00–15:00 Live demo of your modules (spell/potion/market/save)
6) 15:00–20:00 Q&A (≥5 min, keep ~1 min buffer)

---

## 0. 开场（约 20–30s） / Opening (20–30s)

【中文】
大家好，我是李金峰（lijingfeng）。今天我将介绍我们 CS611 的项目《Legends of Valor》，并重点讲我负责实现的几个核心功能：法术施放、药水使用、市场系统的初版实现、障碍物系统，以及存档/读档系统，最后补充我在 UML/架构表达方面的工作。

[EN]
Hi, I’m JinFeng Li (lijingfeng). Today I’ll present our CS611 project, *Legends of Valor*. I’ll focus on the parts I implemented: spell casting, potion usage, the initial market design, the obstacle system, and the save/load system. I’ll also briefly mention my work related to UML/architecture representation.

---

## 1. 项目一句话概述（约 15–20s） / One‑sentence overview (15–20s)

【中文】
《Legends of Valor》是一个受 MOBA 启发的回合制策略游戏：三路对抗、英雄成长与装备、怪物 AI（含寻路），以及完整的控制台交互与存档/读档。

[EN]
*Legends of Valor* is a MOBA‑inspired, turn‑based strategy game with three lanes, hero progression and equipment, monster AI with pathfinding, a rich console UI, and a full save/load system.

---

## 2. 架构与模式（约 45–60s） / Architecture & patterns (45–60s)

【中文】
整体架构上，我们采用了“Ports & Adapters（Hexagonal Architecture）”的思路：
- 引擎层（engine）负责规则与流程；
- 视图层（view）通过接口（ports）与引擎交互；
- 控制台实现作为 adapters，负责渲染与输入呈现。

同时在游戏内部使用多个经典设计模式：
- Command：把英雄动作封装成命令对象（移动、攻击、施法、喝药、市场、存档等）；
- State：游戏循环分阶段（HeroPhase → MonsterPhase → EndOfRoundPhase）；
- Strategy：怪物 AI 可插拔（含 BFS 寻路）；
- Template Method：把战斗流程抽象成模板，具体攻击方式扩展实现。

[EN]
Architecturally, we follow a Ports & Adapters (Hexagonal) approach:
- The engine layer implements rules and game flow.
- The view layer exposes interfaces (ports) used by the engine.
- Console implementations are adapters responsible for rendering and UI interaction.

We also apply multiple design patterns:
- Command for hero actions (move/attack/cast/use potion/market/save…).
- State for the game loop phases (HeroPhase → MonsterPhase → EndOfRoundPhase).
- Strategy for pluggable monster AI (including BFS pathfinding).
- Template Method to structure the combat algorithm with specialized processors.

（你可展示：src/legends/valor/ARCHITECTURE.md 的结构图）
(You may show: src/legends/valor/ARCHITECTURE.md for the structure diagram.)

---

## 3. 我的贡献总览（约 20–30s） / My contributions summary (20–30s)

【中文】
根据 readme.md 的贡献总结，我主要负责：
1) Spell Casting（法术施放系统）
2) Potion Usage（药水使用与校验）
3) Initial Market Design（市场系统初版：买卖、商品展示与交互）
4) Obstacle System（障碍物：生成、交互/移除规则）
5) Save/Load System（存档/读档：GameState/Restorer/序列化）
6) UML Generation（UML/架构表达：帮助把代码结构清晰呈现）

[EN]
Per the “Key Contributions” section in readme.md, my main contributions are:
1) Spell casting system
2) Potion usage with validation
3) Initial market design (buy/sell, goods interaction)
4) Obstacle system (generation and interaction/removal)
5) Save/load system (GameState/Restorer/serialization)
6) UML generation / architecture representation

---

## 4. 贡献细节 1：法术施放（约 1.5–2.5min） / Contribution 1: Spell Casting (1.5–2.5min)

### 4.1 功能目标 / Goal
【中文】
让英雄在回合内能选择法术、校验法力值、选择攻击目标，并对怪物造成伤害与元素减益，同时确保交互清晰。

[EN]
Enable a hero to select a spell, validate mana, choose a target, apply damage and elemental debuffs, with clear UI flow.

### 4.2 关键实现位置 / Key implementation locations
- src/legends/valor/engine/commands/CastSpellCommand.java
- src/legends/valor/engine/combat/SpellCastProcessor.java

### 4.3 设计说明（Command +（可选）Template Method）/ Design notes (Command + (optional) Template Method)
【中文】
- 在 CastSpellCommand 中，我把“施法”做成一个命令：负责用户选择法术、校验 MP、选择目标、计算伤害并应用效果。
- 伤害公式示例：基础伤害 +（敏捷/10000）× 基础伤害（体现 dexterity 对法术的增益）。
- 元素效果：ICE / FIRE / LIGHTNING 对怪物的 defense/baseDamage/dodge 做 10% 下调。

同时，我们也存在一个 SpellCastProcessor，它把施法过程以“战斗模板”的方式实现：
- validate → baseDamage → dodgeChance → defenseReduction → applyDamage → onDefeated
- 这样做便于未来把不同攻击方式统一到同一套战斗框架下。

[EN]
- In CastSpellCommand, I implemented spell casting as a command: spell selection, MP validation, target selection, damage calculation, and effect application.
- Example damage formula: baseDamage + (dexterity/10000) × baseDamage.
- Elemental effects: ICE/FIRE/LIGHTNING reduce monster defense/baseDamage/dodge by 10%.

We also have SpellCastProcessor, which models spell casting using a combat Template Method:
- validate → baseDamage → dodgeChance → defenseReduction → applyDamage → onDefeated
- This helps unify different attack types under a consistent combat framework and supports extension.

### 4.4 Demo 讲法（你可照着念）/ Demo talk track
【中文】
我会在英雄回合按下 C 进入施法：界面列出可用法术；选择后先检查 MP；若范围内没有怪物会提示失败；若有多个目标，系统提供目标选择界面；确认后扣除 MP、计算伤害并施加元素 debuff，击杀则发放金币与经验。

[EN]
During the hero phase, pressing C enters spell casting: the UI lists available spells; after selection we validate MP; if no monsters are in range we show an error; if multiple targets exist, we display a target selection UI; then we consume MP, compute damage, apply debuffs, and grant XP/gold if the monster is defeated.

---

## 5. 贡献细节 2：药水使用（约 45–75s） / Contribution 2: Potion Usage (45–75s)

### 5.1 功能目标 / Goal
【中文】
提供“喝药”的完整交互流程，并加入“智能校验”：避免玩家在 HP/MP 已满时浪费恢复类药水。

[EN]
Provide a complete potion usage flow with “smart validation” to prevent wasting HP/MP potions when already full.

### 5.2 关键实现位置 / Key implementation locations
- src/legends/valor/engine/commands/UsePotionCommand.java

### 5.3 设计说明 / Design notes
【中文】
UsePotionCommand 负责：
- 从库存中筛出 Potion；
- 显示可选列表；
- 玩家选择后，根据药水类型校验是否“当前有效”（HP/MP 满则提示无效）；
- 使用后更新英雄属性并提示结果。

[EN]
UsePotionCommand:
- Filters potions from inventory.
- Displays available choices.
- Validates whether the potion has an effect right now (e.g., HP/MP potions are blocked if already full).
- Applies the effect, updates hero stats, and shows feedback.

---

## 6. 贡献细节 3：市场系统初版（约 1–1.5min） / Contribution 3: Initial Market Design (1–1.5min)

### 6.1 功能目标 / Goal
【中文】
在“英雄基地（Hero Nexus）”提供市场，支持购买/出售，并对“金币不足/等级不足/已装备不可卖”等情况做清晰提示。

[EN]
Provide a market at the Hero Nexus with buy/sell interactions and clear validation messages (insufficient gold, insufficient level, equipped items cannot be sold, etc.).

### 6.2 关键实现位置 / Key implementation locations
- src/legends/valor/engine/commands/MarketCommand.java
- （复用公共服务）src/legends/common/services/MarketService.java
- （展示/渲染）src/legends/valor/view/adapters/renderers/MarketRenderer.java

### 6.3 设计说明（Command + 服务复用）/ Design notes (Command + service reuse)
【中文】
- MarketCommand 把市场交互封装成一个命令：只有站在 Hero Nexus 才可进入；并且不消耗回合（consumesTurn=false）。
- 交易逻辑复用 common 层的 MarketService：买卖价格、扣钱加物品等保持一致，避免重复实现。
- UI 上使用分类标记（例如 W1/A1/S1/P1）帮助玩家快速购买不同类别物品。
- 卖出时会检查“是否装备中”，装备中的物品必须先卸下。

[EN]
- MarketCommand encapsulates market interaction: it’s only available at the Hero Nexus and does not consume the hero’s turn.
- We reuse MarketService from the common layer to avoid duplicating pricing and transaction logic.
- The UI supports category markers (W1/A1/S1/P1) for faster item selection.
- When selling, we block selling equipped items and prompt the user to unequip first.

---

## 7. 贡献细节 4：障碍物系统（约 1–1.5min） / Contribution 4: Obstacle System (1–1.5min)

### 7.1 功能目标 / Goal
【中文】
在地图中加入障碍物，形成策略性地形：既能阻挡移动，又不会把某一路完全堵死；同时提供英雄主动移除障碍的操作。

[EN]
Introduce obstacles as strategic terrain: obstacles block movement but should not fully block a lane; heroes also have an action to remove adjacent obstacles.

### 7.2 关键实现位置 / Key implementation locations
- src/legends/valor/models/map/ValorMap.java（生成与放置策略）
- src/legends/valor/models/map/ValorTileType.java（OBSTACLE 定义）
- src/legends/valor/engine/commands/RemoveObstacleCommand.java（移除障碍命令）
- src/legends/valor/view/adapters/renderers/ValorMapRenderer.java（障碍渲染）

### 7.3 设计说明（保证“可通行性”的放置算法）/ Design notes (ensuring lane passability)
【中文】
在 ValorMap 的地图生成中采用“两阶段策略”：
1) 先生成基础地形（墙、基地、奖励地形、普通地形）；
2) 再“战略性”放置障碍物：每条路每一行最多放置一个障碍，保证同一行另一列仍可通行，从而避免“整行被堵死”。

RemoveObstacleCommand 则提供玩家策略反制：
- 扫描英雄周围 8 个相邻格子，列出可移除的障碍；
- 玩家选择后将该格子变为普通地形并消耗本回合。

[EN]
ValorMap uses a two‑pass generation strategy:
1) Generate base terrain (walls, nexus tiles, bonus terrains, plain tiles).
2) Place obstacles strategically: at most one obstacle per row per lane, ensuring the other lane column in the same row remains accessible, preventing full lane blockage.

RemoveObstacleCommand provides counter‑play:
- It scans the 8 adjacent tiles around the hero.
- Lets the user choose an obstacle to remove.
- Converts it to a plain tile and consumes the hero’s turn.

---

## 8. 贡献细节 5：存档/读档系统（约 1.5–2.5min） / Contribution 5: Save/Load System (1.5–2.5min)

### 8.1 功能目标 / Goal
【中文】
把“当前局面”完整持久化：回合数、难度、三路状态、英雄/怪物位置与属性、库存与装备等；并能从主菜单载入继续游戏。

[EN]
Persist the complete game state (round, difficulty, lane status, hero/monster stats and positions, inventory/equipment, etc.) and allow loading from the main menu to resume play.

### 8.2 关键实现位置 / Key implementation locations
- src/legends/valor/engine/save/SaveLoadService.java
- src/legends/valor/engine/save/GameState.java
- src/legends/valor/engine/save/GameStateRestorer.java
- src/legends/valor/engine/commands/SaveCommand.java
- src/legends/valor/ValorGame.java（主菜单 Load 流程）

### 8.3 设计说明（数据快照 + 文本序列化 + Restorer）/ Design notes (snapshot + text serialization + restorer)
【中文】
- GameState 是“数据快照（DTO）”，只保存必要字段，不直接保存复杂对象引用，便于序列化与版本扩展。
- SaveLoadService 负责：
  - 捕获当前 HeroActionContext / GamePhaseContext 的状态；
  - 写入文本格式（分区：GAME_METADATA / HEROES / MONSTERS）；
  - 列举存档文件；
  - 从文件反序列化回 GameState。
- GameStateRestorer 负责把 GameState 重新组装成运行时对象：
  - 重建 DifficultySettings 与 ValorMap；
  - 逐个还原英雄、怪物以及它们的位置；
  - 还原库存与装备（按名称匹配并重新 equip）。

[EN]
- GameState is a DTO snapshot: it stores only necessary fields instead of complex object graphs, making serialization and future evolution easier.
- SaveLoadService:
  - Captures state from HeroActionContext / GamePhaseContext.
  - Writes a human‑readable text format (sections: GAME_METADATA / HEROES / MONSTERS).
  - Lists save files and deserializes a GameState.
- GameStateRestorer reconstructs runtime objects:
  - Restores DifficultySettings and ValorMap.
  - Recreates heroes/monsters and places them on the map.
  - Restores inventory and re-equips items by matching names.

### 8.4 Demo 讲法 / Demo talk track
【中文】
游戏中按 V 可以保存：输入存档名后写入 saves/ 目录。回到主菜单选择 Load Game，会列出可用存档，选择后恢复到保存时的回合与阵容配置。

[EN]
Press V during the game to save: you enter a save name and it writes into the saves/ folder. From the main menu, choose Load Game to list saves and restore the game back to the saved round and setup.

---

## 9. UML/架构表达（约 20–40s） / UML & architecture representation (20–40s)

【中文】
为了让项目更容易被理解与评分，我们在 README 中给出了结构化的架构说明与 UML/类图提取思路（例如 common 抽取策略、模式分层等）。我的贡献之一是帮助把代码结构用 UML/图示的方式表达出来，便于教授/TA 快速验证我们是否正确使用了 OOD 思想。

[EN]
To make the project easier to understand and grade, we documented the architecture and UML/class‑diagram extraction strategy in README. One of my contributions is helping represent the code structure through UML/diagrams, so instructors can quickly verify our OOD decisions.

---

## 10. 总结收尾（约 15–25s） / Closing (15–25s)

【中文】
总结一下：我负责的部分集中在“玩家成长与交互闭环”——施法与喝药提升战斗策略，市场提供经济系统支撑，障碍物增加地图博弈，存档/读档让游戏体验完整可持续。谢谢。

[EN]
To summarize: my work focuses on completing the player progression and interaction loop—spell casting and potions enrich combat strategy, the market supports the economy, obstacles add tactical depth, and save/load completes the gameplay experience. Thank you.
