# Legends of Valor — 可能提问清单（含参考回答，中英文对照）
# Legends of Valor — Anticipated Design Questions (with bilingual answers)

> 范围说明 / Scope note
> - “所有可能问题”在严格意义上无法穷尽；本文件尽量覆盖教授/TA 在 OOD、架构、可扩展性、边界条件、以及你负责模块（Spell/Potion/Market/Obstacle/SaveLoad）上最可能发问的点。

---

## A. 你负责的功能：Spell Casting（施法）

### Q1. 施法流程是如何组织的？为什么用 Command？
【中文】
我们把“施法”封装成一个命令对象（CastSpellCommand）：命令负责交互、校验、执行与反馈。Command 的好处是把输入按键与行为解耦：新增动作只需实现 HeroCommand 并注册到 Registry。

[EN]
We implement spell casting as a command (CastSpellCommand) that owns the interaction, validation, execution, and feedback. Command decouples input keys from behaviors: new actions only need a new HeroCommand implementation and registry registration.

### Q2. CastSpellCommand 和 SpellCastProcessor 为什么都存在？会不会重复？
【中文】
确实存在职责重叠：CastSpellCommand 内部直接计算伤害并应用效果，而 SpellCastProcessor 以模板方法组织战斗步骤。它们体现了两种实现路径：
- 快速落地的命令式实现（更贴近 UI 交互）；
- 更统一/可扩展的战斗框架实现（Template Method）。
如果进一步重构，我会让 CastSpellCommand 只处理输入与选择，把实际战斗委托给 SpellCastProcessor 以消除重复。

[EN]
Yes, there is overlap: CastSpellCommand directly computes damage/effects, while SpellCastProcessor models the flow via Template Method. They represent two approaches:
- a pragmatic command-driven implementation close to UI;
- a unified extensible combat framework.
A clean refactor would keep CastSpellCommand for input/selection and delegate combat logic to SpellCastProcessor to avoid duplication.

### Q3. 施法的关键校验有哪些？
【中文】
核心校验包括：
- 英雄是否有可用法术（库存筛选 Spell）；
- MP 是否足够（不足则拒绝）；
- 范围内是否存在怪物（否则提示“无目标”）；
- 目标选择合法性（输入解析与取消）。

[EN]
Key validations:
- available spells exist in inventory;
- sufficient MP;
- at least one monster in range;
- valid target selection and cancel handling.

### Q4. 为什么要做元素减益（ICE/FIRE/LIGHTNING）？具体怎么实现？
【中文】
元素减益强化了策略性：玩家可以针对怪物弱点降低其 defense/baseDamage/dodge。实现上在施法命令里根据 Spell.Type 对怪物对应属性做 10% 的 reduction。

[EN]
Debuffs add strategic depth by reducing defense/baseDamage/dodge depending on spell type. We implement this by switching on Spell.Type and applying a 10% reduction to the relevant monster stat.

### Q5. 施法里为什么会出现对 ConsoleValorView 的强制类型转换？这会破坏 Hexagonal 吗？
【中文】
在目标选择时，为了展示“可选目标高亮”，CastSpellCommand 将 View 转成 ConsoleValorView 调用更具体的 UI 能力。这确实让命令依赖了具体 adapter，削弱了 port 的抽象。
改进方向：把“目标选择/高亮”抽象进 View ports（例如 TargetSelectionView），命令只依赖接口。

[EN]
For target highlighting, CastSpellCommand casts the view to ConsoleValorView to call adapter-specific UI, which does weaken the hexagonal abstraction. Improvement: introduce a port (e.g., TargetSelectionView) so commands depend only on interfaces.

### Q6. 法术命中/闪避是如何处理的？可测试性如何？
【中文】
当前使用随机（如 Math.random）决定闪避。优点是简单；缺点是可测试性弱。若要更可测，我会注入 Random 或 RNG 接口，并在测试中使用可控的伪随机源。

[EN]
We currently use randomness (e.g., Math.random) for dodge. It’s simple but less testable. For better testability, inject a Random/RNG interface and use deterministic seeds or fakes in tests.

---

## B. 你负责的功能：Potion Usage（喝药）

### Q7. 你在喝药逻辑里做了什么“smart validation”？为什么需要？
【中文】
我加入了“无效使用”拦截：当 HP/MP 已满时，不允许消耗恢复类药水，避免玩家误操作浪费资源。这提升了用户体验，也减少了不必要的状态变化。

[EN]
I added smart validation to block wasting HP/MP potions when the hero is already full. This improves UX and avoids pointless state changes.

### Q8. 为什么对力量/敏捷/灵巧类药水默认永远可用？
【中文】
这些药水是“增益类”，没有“已满”的概念；即使当前数值很高，增益仍然有意义，因此默认允许使用。

[EN]
Stat‑boost potions (STR/DEX/AGI) don’t have a “full” cap like HP/MP. The buff remains meaningful, so we allow usage by default.

---

## C. 你负责的功能：Market（市场初版）

### Q9. 为什么市场不消耗回合？
【中文】
市场属于“基地行为”，设计上类似 MOBA 的补给与装备管理；不消耗回合可避免玩家在基地操作时被惩罚，体验更合理。实现上 MarketCommand 覆盖 consumesTurn=false。

[EN]
Market is a base/nexus action similar to MOBA shopping and management. Not consuming a turn avoids penalizing players for administrative actions. MarketCommand sets consumesTurn=false.

### Q10. 市场交易逻辑在哪里？你写了多少、复用了多少？
【中文】
交易核心复用了 common 层的 MarketService（买/卖、扣钱、库存变更）。我主要实现了 Valor 侧的进入条件（必须在 Nexus）、交互命令解析、以及 UI 友好的错误提示与分类选择。

[EN]
We reuse MarketService in the common layer for core buy/sell logic (gold updates, inventory mutation). My work focuses on Valor-specific access rules (must be at nexus), command parsing, and UI-friendly feedback with categorized selection.

### Q11. 卖出时为什么禁止卖装备中的物品？
【中文】
避免“已装备但从库存移除”导致状态不一致。实现上先检查 hero.isItemEquipped(item)，若为真则拒绝交易。

[EN]
To avoid inconsistent state (equipped item removed from inventory). We check hero.isItemEquipped(item) and block the sale if true.

---

## D. 你负责的功能：Obstacle System（障碍物）

### Q12. 障碍物是怎么生成的？如何保证不会把整条路堵死？
【中文】
地图生成采用两阶段：先生成基础地形，再放置障碍。放置时按 lane 分配，并且在每一行最多放一个障碍，同时检查同一行另一个 lane 列仍可通行（otherColAccessible），从而避免整行被堵死。

[EN]
We generate base terrain first, then place obstacles in a second pass. For each lane, we place at most one obstacle per row and ensure the other lane column in the same row remains accessible (otherColAccessible), preventing full blockage.

### Q13. 为什么需要“移除障碍”的动作？它如何与策略/平衡相关？
【中文】
障碍物会改变最短路径并影响交战节奏；移除动作提供玩家反制手段，避免“地形随机”导致过度不公平。移除会消耗回合，是一种策略选择：短期损失换长期通路。

[EN]
Obstacles change shortest paths and pacing. Removal gives players counter‑play against unlucky terrain randomness. Since it consumes a turn, it’s a strategic tradeoff: short‑term cost for long‑term mobility.

---

## E. 你负责的功能：Save/Load（存档/读档）

### Q14. 你们为什么用 GameState DTO，而不是直接序列化对象图？
【中文】
直接序列化对象图容易引入循环引用、版本兼容问题，以及不必要的字段。DTO 快照方式更稳定：只保存必要字段，文件格式更可控，也更便于扩展和调试。

[EN]
Serializing full object graphs can introduce cycles, versioning problems, and unnecessary data. A DTO snapshot is more stable: we store only essential fields, keep the file format controlled, and make it easier to extend and debug.

### Q15. SaveLoadService、GameState、GameStateRestorer 三者职责如何划分？
【中文】
- GameState：纯数据结构（snapshot）；
- SaveLoadService：捕获/序列化/反序列化/列出存档文件（I/O）；
- GameStateRestorer：把 snapshot 还原成运行时对象并放回地图。
这种划分符合 SRP，降低耦合。

[EN]
- GameState: pure data snapshot.
- SaveLoadService: capture/serialize/deserialize/list saves (I/O).
- GameStateRestorer: rebuild runtime objects and place them on the map.
This follows SRP and reduces coupling.

### Q16. 存档文件格式是什么？为什么选文本而不是二进制？
【中文】
文本格式分区写入（例如 [GAME_METADATA] / [HEROES] / [MONSTERS]），可读性强、易于调试与演示，也便于后续手工检查。
缺点是体积更大、解析更脆弱；如果要更稳健，可以加版本号、校验和或迁移逻辑。

[EN]
We use a sectioned human-readable text format ([GAME_METADATA] / [HEROES] / [MONSTERS]). It’s easy to debug, demo, and inspect. Downsides: larger size and more fragile parsing. A robust evolution would add versioning, checksums, and migrations.

### Q17. 读档后如何保证位置、库存、装备都一致？
【中文】
- 位置：Restorer 重建对象后调用 map.placeHero / map.placeMonster；
- 库存：遍历保存的 ItemState 逐个创建 Item 并加入 inventory；
- 装备：保存装备名称，恢复时在 inventory 内匹配同名 item 并 equip。

[EN]
- Positions: Restorer places entities via map.placeHero / map.placeMonster.
- Inventory: recreate each Item from saved ItemState and add to inventory.
- Equipment: store equipped item names; on restore, find matching items in inventory and re-equip.

### Q18. 存档是否保存了“地图本身”的所有信息？比如障碍、地形加成？
【中文】
当前实现倾向于“重建地图 + 放置单位”，并保存部分与地形相关的状态（例如 terrain bonus 字段）。如果教授追问“是否保证地图地形完全一致”，最佳答案是：
- 要完全一致，应该保存地图 seed（从地图生成时固定）或直接保存 tiles 网格；
- 目前实现可以作为可扩展方向：在 GameState 增加 tile grid 字段或固定 seed 的来源。

[EN]
We currently reconstruct the map and place entities, and store some terrain-related state. If asked about guaranteeing identical map tiles, the best answer is:
- For full fidelity, store the original map seed (from map generation time) or persist the tile grid.
- This is an extensibility point: add tile grid fields in GameState or persist a stable seed source.

---

## F. OOD / SOLID / Hexagonal（OOD 与设计原则）

### Q19. 你在自己负责模块里，如何体现 SRP？
【中文】
以存档为例：GameState 只存数据；SaveLoadService 只做 I/O 与序列化；Restorer 只做对象重建。施法/喝药/市场也遵循“命令只负责一个动作”的原则。

[EN]
Example in save/load: GameState stores data only; SaveLoadService handles I/O and serialization; Restorer reconstructs objects. Spell/potion/market are each isolated as a single command action.

### Q20. 你如何解释“common 抽取”的收益？
【中文】
把通用的实体/物品/库存/市场交易等抽到 common，可让多个游戏复用并保持一致规则，减少重复代码，同时使 Valor 只专注于地图/三路规则/AI/UI 等差异化部分。

[EN]
Extracting shared entities/items/inventory/market logic into common enables reuse across multiple games, keeps rules consistent, reduces duplication, and lets Valor focus on its unique map/lane/AI/UI behaviors.

### Q21. Hexagonal 架构的边界在哪里？引擎如何做到不依赖 UI 细节？
【中文】
理想边界是：engine 只依赖 view ports（接口），不依赖具体 console adapter。当前少数地方为了高亮交互做了具体类型转换，这是可改进点：把这些能力抽象到 port。

[EN]
Ideally, the engine depends only on view ports (interfaces), not concrete console adapters. A few areas currently cast to console views for highlighting; the improvement is to move those capabilities into a port.

---

## G. 可扩展性与改进方向（加分题）

### Q22. 如果要增加一种新法术或新效果，你会怎么做？
【中文】
- 新法术类型：扩展 Spell.Type 与对应效果处理逻辑；
- 更好的做法：把效果做成策略（SpellEffectStrategy），避免 switch 过长，并可复用/组合。

[EN]
- Add new Spell.Type and implement its effect.
- A better design: model effects as strategies (SpellEffectStrategy) to avoid large switches and enable composition.

### Q23. 如果要让存档向后兼容（版本升级），你会加什么机制？
【中文】
- 存档头加入 version 字段；
- 解析时根据版本走不同分支或迁移；
- 对缺失字段使用默认值；
- 可加入 checksum 做基本完整性校验。

[EN]
- Add a version field in save header.
- Parse with version-aware logic or migrations.
- Default missing fields.
- Optional checksum for integrity.

### Q24. 如果要写单元测试，你会先测哪一块？怎么测？
【中文】
优先测“纯逻辑”部分：
- SaveLoadService 的序列化/反序列化一致性（给定固定 GameState 生成文本再读回）；
- Potion 的 isPotionUseful 逻辑；
- MarketService 交易边界（金币不足/等级不足）；
随机性部分通过注入 RNG 来测试。

[EN]
Start with pure logic:
- SaveLoadService round-trip serialization for a fixed GameState.
- Potion usefulness validation.
- MarketService transaction boundaries.
Handle randomness by injecting RNG.
