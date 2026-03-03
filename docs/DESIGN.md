# Cozy World 设计文档

## 核心架构：剧组模型 (Theater Model)

整个系统用"剧组拍戏"来比喻，分为三个完全独立的部门：

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           应用层                                         │
│                 CharacterAgents │ Game │ CLI                            │
└────────────────────────────────────────────────────────────────────────┘
                                    │
         ┌──────────────────────────┼──────────────────────────┐
         │                          │                          │
         ▼                          ▼                          ▼
┌────────────────────┐    ┌────────────────────┐    ┌────────────────────┐
│  引擎层 (WRITE)     │    │  感知层 (READ)     │    │  制图服务 (OFFLINE) │
│                    │    │                    │    │                    │
│  SimulationService │    │  PerceptionPipeline│    │  GeoJSONImporter   │
│  CollapseService   │    │  Filters           │    │  RegionBuilder     │
└────────────────────┘    └────────────────────┘    └────────────────────┘
         │                          │                          │
         │ write                    │ read                     │ output
         ▼                          ▼                          ▼
┌────────────────────────────────────────────────────────────────────────┐
│                           数据层                                        │
│  ┌─────────────────────┐    ┌─────────────────────┐                   │
│  │  Atlas (布景组)      │    │  Ledger (道具组)     │                   │
│  │  只读静态地图        │    │  读写动态状态        │                   │
│  │  墙、门、材质        │    │  位置、物品、线索     │                   │
│  └─────────────────────┘    └─────────────────────┘                   │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 三个部门职责

### 1. 布景组 (Atlas) - 只读静态地图

**职责**：搭建舞台。墙在哪里、门在哪里、楼梯有多高。

**特点**：
- 一旦加载，永不修改
- 纯几何和物理属性
- 没有描述文本（描述由感知层生成）

```python
# Atlas 只提供查询，不提供修改
atlas = Atlas.from_json("atlas.json")

building = atlas.get_building("library")
can_see, obstacles = atlas.can_see(coord_a, coord_b)
path_found, path, distance = atlas.find_path("library", "cafe")
```

### 2. 道具组 (Ledger) - 读写动态状态

**职责**：管理所有能动的东西。谁拿了杯子？门是开是关？

**特点**：
- 单一真理源（如果Ledger说门开了，那它对所有人都是开的）
- 存档/读档只需序列化Ledger
- 纯CRUD，没有业务逻辑

```python
ledger = Ledger()

# CRUD 操作
ledger.set_entity(EntityState(...))
ledger.set_item(ItemState(...))
ledger.set_detail(GeneratedDetail(...))  # 薛定谔坍缩

# 查询
entity = ledger.get_entity("emma")
items = list(ledger.items_at("office"))
```

### 3. 物理导演 (SimulationService) - 写操作

**职责**：处理移动、交互、物理变化。

**规则**：
- 读取 Atlas（验证）+ Ledger（当前状态）
- 只写入 Ledger

```python
simulation = SimulationService(atlas, ledger)

# 执行动作
result = simulation.move_entity("emma", "library")
result = simulation.place_item("key", "Golden Key", "office")
result = simulation.inject_clue("blood_stain", "crime_scene", reveals=[...])
```

### 4. 薛定谔引擎 (CollapseService) - 细节生成

**职责**：懒加载细节生成。

**原理**：
- 容器内容在被检查前不存在
- 检查时生成，并写入Ledger
- 下次任何人检查，返回相同内容

```python
collapse = CollapseService(atlas, ledger, llm_generator)

# 第一次检查 - 生成内容
detail = collapse.examine_container("desk_drawer", "emma")
# → "一张揉皱的电影票，日期是上周二..."

# 第二次检查 - 返回已坍缩的内容
detail = collapse.examine_container("desk_drawer", "bob")
# → 完全相同的内容
```

### 5. 摄影师 (PerceptionPipeline) - 只读感知

**职责**：把冷冰冰的数据变成有感情的文字。

**流程**：
1. 取景：从 Atlas 拿房间信息，从 Ledger 拿物品
2. 过滤：太黑了？看不见物品 → 剔除
3. 修饰：侦探高亮线索，凶手感到恐慌
4. 输出：一段叙事文本

```python
perception = PerceptionPipeline(atlas, ledger)

# 罗生门效果：同一地点，不同体验
emma_view = perception.render(ObserverContext(
    entity_id="emma",
    skills={"investigation": 0.9}
))
# → "桌上的茶杯边缘有奇怪的残留物..."

linda_view = perception.render(ObserverContext(
    entity_id="linda",
    emotional_state={"guilt": 0.9}
))
# → "我的办公室...一切看起来正常...对吧？"
```

### 6. 探索服务 (ExplorationService) - 认知地图

**职责**：处理"角色知道什么"的问题。

**原理**：
- 角色不会立刻知道建筑的所有布局
- 需要探索才能发现新区域
- 认知地图记录已发现的位置

**信息分层**：
1. **公开信息**：建筑名称、类型（可以从外面看到）
2. **可见信息**：当前位置 + 相邻位置（通过门/窗）
3. **记忆信息**：之前探索过的位置

```python
exploration = ExplorationService(atlas, ledger)

# 角色在 lobby，想知道能看到什么
layout = exploration.get_visible_layout("emma", "lobby")

# 返回：
# - lobby 的完整信息（当前位置）
# - office, reading_room 的部分信息（通过门能看到）
# - 之前探索过的其他房间（记忆）

# 简化接口
visible = exploration.what_can_i_see("emma", "lobby")
# → {"current_location": {...}, "visible_exits": [...], "remembered_locations": [...]}

# 移动时自动记录探索
result = sim.move_entity("emma", "kitchen")
print(result.data["is_new_discovery"])  # True if first visit
```

---

## 完整数据流示例

**场景**：Emma 走进图书馆，检查桌子，发现抽屉锁着。

```
玩家输入: "look at library"
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│ 1. PERCEPTION (Read) - 感知阶段                             │
│    • 读取 Atlas: 图书馆大厅几何                              │
│    • 读取 Ledger: 大厅里有张桌子                             │
│    • 应用 Emma 的技能滤镜                                    │
│    • 输出: "你站在宏伟的图书馆里，阳光洒在一张古老的橡木桌上。" │
└─────────────────────────────────────────────────────────────┘

玩家输入: "examine desk"
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. COLLAPSE (Write) - 薛定谔坍缩                            │
│    • 检查 Ledger: 桌子的 details 是空的                      │
│    • 调用 LLM: "给这张桌子生成细节"                          │
│    • LLM 返回: "桌角刻着字母 'L.M.'，有一个上锁的抽屉"        │
│    • 写入 Ledger: desk.details = "..."                      │
└─────────────────────────────────────────────────────────────┘

玩家输入: "open drawer"
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. SIMULATION (Write) - 物理阶段                            │
│    • 读取 Ledger: drawer.status == "locked"                 │
│    • 拒绝操作                                               │
│    • 返回: "抽屉锁得死死的。"                                 │
└─────────────────────────────────────────────────────────────┘

玩家输入: "look at desk"
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. PERCEPTION (Read) - 再次感知                             │
│    • 读取 Ledger: 这次有桌子的细节了                          │
│    • 输出: "这是一张橡木桌，你注意到桌角的 'L.M.' 刻痕        │
│            和那个紧锁的抽屉。"                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 为什么这样设计？

### 1. 高内聚、低耦合

每个模块只做一件事：
- Atlas: 几何查询
- Ledger: 状态CRUD
- Simulation: 物理动作
- Collapse: 细节生成
- Perception: 视角渲染
- Exploration: 认知地图

### 2. 读写分离 (CQRS)

- **写操作** (Engine): 修改 Ledger
- **读操作** (Perception): 只读 Atlas + Ledger
- 好处：可以缓存读操作，并行处理

### 3. 存档简化

只需要保存 Ledger：
```python
# 存档
ledger.save("save.json")

# 读档
ledger = Ledger.from_json("save.json")
```

Atlas 是只读的，可以和存档分开存储。

### 4. 测试友好

每个模块可以独立测试：
```python
# 测试 Atlas
atlas = Atlas.from_dict({...})
assert atlas.can_see(a, b) == (True, [])

# 测试 Ledger
ledger = Ledger()
ledger.set_entity(...)
assert ledger.get_entity("emma") is not None

# 测试 Perception
perception = PerceptionPipeline(mock_atlas, mock_ledger)
view = perception.render(context)
assert "library" in view.narrative
```

### 5. AI 工作分离

- **CollapseService**: 用 AI 做创造（生成新内容）
- **PerceptionPipeline**: 用 AI 做修饰（根据角色写文案）
- 两个 Prompt 不会打架

---

## 文件结构

```
cozy_world/
├── cozy_world/
│   ├── __init__.py           # 公共 API
│   │
│   ├── atlas/                # 🎭 布景组 (只读)
│   │   ├── models.py         # Region, Building, Room
│   │   └── service.py        # Atlas
│   │
│   ├── ledger/               # 📋 道具组 (读写)
│   │   ├── models.py         # EntityState, ItemState, Detail
│   │   └── service.py        # Ledger
│   │
│   ├── engine/               # ⚙️ 引擎层 (写)
│   │   ├── simulation.py     # SimulationService
│   │   └── collapse.py       # CollapseService
│   │
│   ├── perception/           # 📷 感知层 (读)
│   │   ├── models.py         # ObserverContext, SubjectiveView, Snapshots
│   │   ├── pipeline.py       # PerceptionPipeline
│   │   ├── exploration.py    # ExplorationService (认知地图)
│   │   └── filters/          # 物理/技能滤镜
│   │
│   └── cartography/          # 🗺️ 制图服务 (离线)
│       ├── importer.py       # GeoJSON 导入
│       └── builder.py        # 程序化构建
│
├── examples/
│   └── maple_creek/
│       ├── atlas.json        # 静态地图
│       ├── ledger.json       # 初始状态
│       └── demo.py           # 演示脚本
│
└── tests/
```

---

## 罗生门效应 (Rashomon Effect)

同一物理空间，不同主观体验：

```python
# 侦探 Emma
emma_ctx = ObserverContext(
    entity_id="emma",
    skills={"investigation": 0.9},
    knowledge=["受害者被毒死了"],
    suspicions=["linda"],
)
# → "桌上的茶杯边缘有奇怪的残留物..."

# 凶手 Linda
linda_ctx = ObserverContext(
    entity_id="linda",
    skills={"investigation": 0.3},
    secrets=["我下的毒"],
    emotional_state={"guilt": 0.9},
)
# → "我的办公室...一切看起来正常...正常...对吧？"

# 路人甲
visitor_ctx = ObserverContext(
    entity_id="visitor",
    skills={"investigation": 0.2},
)
# → "一间安静的办公室。"
```

**关键**：描述的差异来自 ObserverContext 的差异，不是随机的。
- 高侦查技能 → 发现线索
- 高愧疚感 → 证据看起来更显眼、更可怕
- 有相关知识 → 注意到相关细节

---

## 空间预算系统 (Spatial Budget System)

防止薛定谔坍缩时生成不合理的内容（如"一个房间有15张巨大桌子"）。

### 设计原则

```
Atlas (静态)                    Ledger (动态)
┌─────────────────────┐        ┌─────────────────────┐
│ ContainerDef        │        │ ContainerState      │
│ - container_id      │        │ - is_open           │
│ - item_capacity: 5  │   →    │ - is_locked         │
│ - surface_capacity  │        │ - contents_collapsed│
│ - search_difficulty │        │ - examined_by       │
└─────────────────────┘        └─────────────────────┘
```

### 核心模型

```python
# Atlas 定义容器的物理属性（不变）
class ContainerDef(BaseModel):
    container_id: str
    name: str
    container_type: str  # "desk", "drawer", "bookshelf"
    item_capacity: int = 5      # 最多放几个物品
    surface_capacity: int = 3   # 表面能放几个
    can_lock: bool = False
    search_difficulty: float = 0.0  # 搜索难度

# Ledger 追踪容器的状态（可变）
class ContainerState(BaseModel):
    container_id: str
    is_open: bool = False
    is_locked: bool = False
    contents_collapsed: bool = False  # 内容是否已生成
```

### 工作流程

```python
collapse = CollapseService(atlas, ledger)

# 检查 desk_drawer_bottom 时，CollapseService 会：
# 1. 从 Atlas 获取容量限制 (item_capacity=6)
# 2. 从 Ledger 获取当前物品数量
# 3. 将剩余容量传给 LLM generator
# 4. LLM 生成的物品数量不能超过容量

detail = collapse.examine_container("desk_drawer_bottom", "emma", "office")
```

---

## 证据蓝图系统 (Evidence Blueprint System)

解决问题：在薛定谔系统中，如何确保凶案现场的证据存在？

### 设计原则

```
EvidenceBlueprint = 约束 + 变化

约束 (MUST)：
- 必须出现在指定容器
- 必须包含指定物品
- 必须能揭示指定事实

变化 (CAN VARY)：
- 具体外观（破旧/崭新）
- 摆放位置（藏在纸下/放在角落）
- 周围物品（和什么放在一起）
```

### 核心模型

```python
class EvidenceBlueprint(BaseModel):
    evidence_id: str
    required_in: str  # 必须出现在哪个容器

    # 内容约束
    must_contain: list[str]          # 必须生成的物品
    appearance_hints: list[str]      # 外观提示
    forbidden_details: list[str]     # 禁止生成的内容

    # 发现
    discoverable_facts: list[str]    # 发现后揭示的事实
    min_discovery_skill: float       # 发现所需技能

    # 状态
    discovered: bool = False
```

### 使用示例

```python
# 在 ledger.json 中定义证据蓝图
{
    "evidence_blueprints": {
        "poison_bottle": {
            "evidence_id": "poison_bottle",
            "required_in": "desk_drawer_bottom",
            "must_contain": ["small glass bottle", "residue of clear liquid"],
            "appearance_hints": ["hidden under papers", "label partially torn"],
            "forbidden_details": ["brand name visible", "fingerprints obvious"],
            "discoverable_facts": [
                "The poison was purchased recently",
                "The bottle matches the residue in the tea cup"
            ],
            "min_discovery_skill": 0.6
        }
    }
}

# 当 Emma 检查 desk_drawer_bottom 时
detail = collapse.examine_container("desk_drawer_bottom", "emma", "office")
# LLM 收到约束：必须生成 poison_bottle 相关内容
# 但具体描述由 LLM 创作
```

### 数据流

```
Emma 检查 desk_drawer_bottom
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│ CollapseService                                          │
│  1. 检查容器是否已坍缩 (Ledger.is_container_collapsed)    │
│  2. 获取容量限制 (Atlas.get_container_def)               │
│  3. 获取证据蓝图 (Ledger.get_evidence_for_container)     │
│  4. 构建 context 传给 LLM generator                      │
│  5. 标记容器已坍缩                                        │
└─────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│ LLM Generator (示例)                                     │
│                                                         │
│ Context:                                                │
│   container_id: "desk_drawer_bottom"                    │
│   remaining_capacity: 4                                 │
│   required_evidence: [                                  │
│     {must_contain: ["small glass bottle", ...],        │
│      appearance_hints: ["hidden under papers", ...]}   │
│   ]                                                     │
│                                                         │
│ 生成:                                                   │
│   "抽屉里杂乱地堆着一些旧文件。在纸堆下面，                 │
│    你发现了一个小玻璃瓶，标签已经被撕掉一半。               │
│    瓶中还残留着一些透明液体..."                           │
└─────────────────────────────────────────────────────────┘
```

---

## 总结

| 组件 | 类比 | 读/写 | 职责 |
|------|------|-------|------|
| Atlas | 布景组 | 只读 | 静态地图查询 |
| Ledger | 道具组 | 读写 | 动态状态CRUD |
| SimulationService | 物理导演 | 写 | 物理动作执行 |
| CollapseService | 薛定谔引擎 | 写 | 细节懒生成 |
| PerceptionPipeline | 摄影师 | 读 | 主观视角渲染 |
| ExplorationService | 探索者 | 读 | 认知地图查询 |
| Cartography | 制图师 | 离线 | 地图创建/编辑 |

这个架构实现了：
1. **高内聚低耦合**：每个模块职责单一
2. **读写分离**：CQRS 模式
3. **数据不可变**：Atlas 只读，Ledger 是唯一写入点
4. **罗生门效应**：同一现实，不同体验
5. **薛定谔细节**：懒加载，按需生成
6. **空间预算**：容器容量限制，防止过度生成
7. **证据蓝图**：剧情必需证据的约束生成
8. **认知地图**：角色需要探索才能了解环境
9. **结构化错误**：精确的错误码便于处理
10. **事件系统**：可追踪的世界变化

---

## 错误码与事件系统

### 结构化错误码 (SimulationErrorCode)

所有 SimulationService 操作返回 `SimulationResult`，包含结构化错误码：

```python
from cozy_world import SimulationErrorCode

result = sim.move_entity("emma", "office")
if not result.ok:
    match result.error_code:
        case SimulationErrorCode.DOOR_LOCKED:
            print("门锁着，需要钥匙")
        case SimulationErrorCode.LOCATION_NOT_ADJACENT:
            print("位置不相邻")
        case SimulationErrorCode.ENTITY_NOT_FOUND:
            print("实体不存在")
```

**错误码分类**：
- 实体相关：`ENTITY_NOT_FOUND`, `ENTITY_ALREADY_EXISTS`
- 位置相关：`LOCATION_NOT_FOUND`, `LOCATION_NOT_ADJACENT`
- 门相关：`DOOR_LOCKED`, `KEY_REQUIRED`, `DOOR_ALREADY_OPEN`
- 物品相关：`ITEM_NOT_FOUND`, `CONTAINER_FULL`, `CONTAINER_LOCKED`
- 线索相关：`CLUE_NOT_FOUND`, `CLUE_ALREADY_DISCOVERED`

### 事件系统 (WorldEvent)

每个写操作都会生成事件，便于追踪世界变化：

```python
from cozy_world import EventType, WorldEvent

result = sim.move_entity("emma", "office")
for event in result.events:
    print(f"{event.event_type}: {event.data}")
# → EventType.ENTITY_LEFT: {"from": "lobby"}
# → EventType.ENTITY_ENTERED: {"to": "office"}
# → EventType.LOCATION_EXPLORED: {"location": "office"}
```

**事件类型**：
- 移动：`ENTITY_MOVED`, `ENTITY_ENTERED`, `ENTITY_LEFT`
- 门：`DOOR_OPENED`, `DOOR_CLOSED`, `DOOR_LOCKED`, `DOOR_UNLOCKED`
- 发现：`CLUE_DISCOVERED`, `EVIDENCE_DISCOVERED`, `LOCATION_EXPLORED`
- 容器：`CONTAINER_OPENED`, `CONTAINER_COLLAPSED`
- 物品：`ITEM_PICKED_UP`, `ITEM_DROPPED`, `ITEM_PLACED`

### 用途

1. **游戏日志**：记录玩家行为
2. **AI 感知**：NPC 可以"听到"附近的事件
3. **成就系统**：追踪特定事件触发成就
4. **调试**：追踪状态变化
