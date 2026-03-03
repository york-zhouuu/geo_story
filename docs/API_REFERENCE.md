# Cozy World API 参考文档

本文档详细描述 Cozy World 地图服务的所有 API 接口。

---

## 目录

1. [快速开始](#快速开始)
2. [Atlas - 静态地图查询](#atlas---静态地图查询)
3. [Ledger - 动态状态管理](#ledger---动态状态管理)
4. [SimulationService - 模拟服务](#simulationservice---模拟服务)
5. [CollapseService - 坍缩服务](#collapseservice---坍缩服务)
6. [NavigationService - 导航服务](#navigationservice---导航服务)
7. [PerceptionPipeline - 感知管线](#perceptionpipeline---感知管线)
8. [ExplorationService - 探索服务](#explorationservice---探索服务)
9. [错误码与事件系统](#错误码与事件系统)
10. [数据模型](#数据模型)

---

## 快速开始

### 安装

```bash
cd cozy_world
pip install -e ".[dev]"
```

### 初始化服务

```python
from cozy_world import (
    Atlas, Ledger,
    SimulationService, CollapseService, NavigationService,
    PerceptionPipeline, ObserverContext, ExplorationService,
    SimulationErrorCode, EventType, WorldEvent
)

# 加载数据
atlas = Atlas.from_json("examples/maple_creek/atlas.json")
ledger = Ledger.from_json("examples/maple_creek/ledger.json")

# 创建服务
sim = SimulationService(atlas, ledger)
collapse = CollapseService(atlas, ledger)
nav = NavigationService(atlas, ledger)
perception = PerceptionPipeline(atlas, ledger)
exploration = ExplorationService(atlas, ledger)
```

---

## Atlas - 静态地图查询

Atlas 提供只读的静态地图数据查询，包括建筑、房间、门、容器定义等。

### 初始化

```python
# 从 JSON 文件加载
atlas = Atlas.from_json("path/to/atlas.json")

# 从 Region 对象创建
atlas = Atlas(region)
```

### 位置查询

#### `get_location(location_id: str) -> Building | Room | None`

获取位置信息（建筑或房间）。

| 参数 | 类型 | 说明 |
|------|------|------|
| `location_id` | `str` | 位置 ID |

| 返回值 | 类型 | 说明 |
|--------|------|------|
| 位置对象 | `Building \| Room \| None` | 建筑或房间，不存在返回 None |

```python
location = atlas.get_location("office")
# → Room(id="office", name="Office", ...)

location = atlas.get_location("library")
# → Building(id="library", name="Maple Creek Public Library", ...)
```

#### `get_center(location_id: str) -> Coord | None`

获取位置的中心坐标。

| 参数 | 类型 | 说明 |
|------|------|------|
| `location_id` | `str` | 位置 ID |

| 返回值 | 类型 | 说明 |
|--------|------|------|
| 坐标 | `Coord \| None` | 中心点坐标 |

```python
center = atlas.get_center("office")
# → Coord(x=15.0, y=8.0)
```

#### `get_room(room_id: str) -> Room | None`

获取房间信息。

```python
room = atlas.get_room("reading_room")
# → Room(id="reading_room", name="Reading Room", ...)
```

#### `get_building(building_id: str) -> Building | None`

获取建筑信息。

```python
building = atlas.get_building("library")
# → Building(id="library", name="Maple Creek Public Library", rooms={...})
```

### 门查询

#### `get_door(door_id: str) -> DoorDef | None`

获取门的静态定义。

| 参数 | 类型 | 说明 |
|------|------|------|
| `door_id` | `str` | 门 ID |

| 返回值 | 类型 | 说明 |
|--------|------|------|
| 门定义 | `DoorDef \| None` | 门的静态属性 |

```python
door = atlas.get_door("door_lobby_office")
# → DoorDef(
#     door_id="door_lobby_office",
#     from_room="lobby",
#     to_room="office",
#     can_lock=True,
#     lock_key_id="office_key"
# )
```

#### `get_door_between(room1_id: str, room2_id: str) -> DoorDef | None`

获取两个房间之间的门。

```python
door = atlas.get_door_between("lobby", "office")
# → DoorDef(door_id="door_lobby_office", ...)
```

#### `get_all_doors() -> list[DoorDef]`

获取所有门定义。

```python
doors = atlas.get_all_doors()
# → [DoorDef(...), DoorDef(...), ...]
```

### 容器查询

#### `get_container_def(container_id: str) -> ContainerDef | None`

获取容器的静态定义。

| 参数 | 类型 | 说明 |
|------|------|------|
| `container_id` | `str` | 容器 ID |

| 返回值 | 类型 | 说明 |
|--------|------|------|
| 容器定义 | `ContainerDef \| None` | 容器的静态属性 |

```python
container = atlas.get_container_def("desk")
# → ContainerDef(
#     container_id="desk",
#     name="Oak Desk",
#     container_type="desk",
#     item_capacity=8,
#     surface_capacity=6,
#     can_lock=True,
#     search_difficulty=0.3
# )
```

### 空间查询

#### `find_path(from_id: str, to_id: str) -> list[str] | None`

查找两点之间的基础路径（仅基于显式连接）。

> 注意：推荐使用 `NavigationService.find_route()` 获取更完整的导航信息。

```python
path = atlas.find_path("lobby", "office")
# → ["lobby", "office"]
```

#### `has_line_of_sight(from_coord: Coord, to_coord: Coord, room_id: str) -> bool`

检查同一房间内两点之间是否有视线。

```python
has_los = atlas.has_line_of_sight(
    Coord(x=10, y=5),
    Coord(x=15, y=8),
    "office"
)
# → True
```

---

## Ledger - 动态状态管理

Ledger 管理所有动态状态：实体位置、物品、门状态、线索等。

### 初始化

```python
# 从 JSON 文件加载
ledger = Ledger.from_json("path/to/ledger.json")

# 创建空 Ledger
ledger = Ledger()
```

### 保存状态

#### `to_json(path: str) -> None`

保存状态到 JSON 文件。

```python
ledger.to_json("save/game_state.json")
```

### 实体管理

#### `get_entity(entity_id: str) -> EntityState | None`

获取实体状态。

| 参数 | 类型 | 说明 |
|------|------|------|
| `entity_id` | `str` | 实体 ID |

| 返回值 | 类型 | 说明 |
|--------|------|------|
| 实体状态 | `EntityState \| None` | 实体的当前状态 |

```python
entity = ledger.get_entity("emma")
# → EntityState(
#     entity_id="emma",
#     location_id="lobby",
#     position=Coord(x=10, y=5),
#     activity="investigating",
#     arrived_at=datetime(...)
# )
```

#### `set_entity(entity: EntityState) -> None`

设置实体状态。

```python
from cozy_world.ledger.models import EntityState
from cozy_world.core.types import Coord

entity = EntityState(
    entity_id="emma",
    location_id="office",
    position=Coord(x=15, y=8),
    activity="searching desk"
)
ledger.set_entity(entity)
```

#### `remove_entity(entity_id: str) -> bool`

移除实体。

```python
success = ledger.remove_entity("emma")
# → True
```

#### `entities_at(location_id: str) -> list[EntityState]`

获取某位置的所有实体。

```python
entities = ledger.entities_at("lobby")
# → [EntityState(entity_id="emma", ...), EntityState(entity_id="linda", ...)]
```

### 物品管理

#### `get_item(item_id: str) -> ItemState | None`

获取物品状态。

| 参数 | 类型 | 说明 |
|------|------|------|
| `item_id` | `str` | 物品 ID |

| 返回值 | 类型 | 说明 |
|--------|------|------|
| 物品状态 | `ItemState \| None` | 物品的当前状态 |

```python
item = ledger.get_item("office_key")
# → ItemState(
#     item_id="office_key",
#     name="Office Key",
#     held_by="librarian",
#     is_hidden=False
# )
```

#### `set_item(item: ItemState) -> None`

设置物品状态。

```python
from cozy_world.ledger.models import ItemState

item = ItemState(
    item_id="notebook",
    name="Mysterious Notebook",
    location_id="office",
    is_hidden=True,
    discovery_skill=0.7
)
ledger.set_item(item)
```

#### `items_at(location_id: str) -> list[ItemState]`

获取某位置的所有物品。

```python
items = ledger.items_at("office")
# → [ItemState(...), ItemState(...)]
```

#### `items_in(container_id: str) -> list[ItemState]`

获取容器内的所有物品。

```python
items = ledger.items_in("desk")
# → [ItemState(container_id="desk", ...), ...]
```

#### `items_held_by(entity_id: str) -> list[ItemState]`

获取实体持有的所有物品。

```python
items = ledger.items_held_by("emma")
# → [ItemState(held_by="emma", ...), ...]
```

### 门状态管理

#### `is_door_open(door_id: str) -> bool`

检查门是否打开。

```python
is_open = ledger.is_door_open("door_lobby_office")
# → True
```

#### `is_door_locked(door_id: str) -> bool`

检查门是否锁定。

```python
is_locked = ledger.is_door_locked("door_lobby_office")
# → False
```

#### `open_door(door_id: str, by: str) -> None`

打开门（底层方法，推荐使用 SimulationService）。

```python
ledger.open_door("door_lobby_office", "emma")
```

#### `close_door(door_id: str, by: str) -> None`

关闭门。

```python
ledger.close_door("door_lobby_office", "emma")
```

#### `lock_door(door_id: str, by: str) -> None`

锁定门（底层方法，不检查钥匙）。

```python
ledger.lock_door("door_lobby_office", "librarian")
```

#### `unlock_door(door_id: str, by: str) -> None`

解锁门。

```python
ledger.unlock_door("door_lobby_office", "librarian")
```

### 容器状态管理

#### `get_container_state(container_id: str) -> ContainerState | None`

获取容器的动态状态。

```python
state = ledger.get_container_state("desk")
# → ContainerState(
#     container_id="desk",
#     is_open=False,
#     contents_collapsed=False
# )
```

#### `set_container_state(state: ContainerState) -> None`

设置容器状态。

```python
from cozy_world.ledger.models import ContainerState

state = ContainerState(
    container_id="desk",
    is_open=True,
    contents_collapsed=True
)
ledger.set_container_state(state)
```

### 线索管理

#### `get_clue(clue_id: str) -> ClueState | None`

获取线索状态。

```python
clue = ledger.get_clue("bloody_letter")
# → ClueState(
#     clue_id="bloody_letter",
#     location_id="office",
#     reveals=["The victim knew the killer"],
#     min_skill=0.5,
#     discovered_by=[]
# )
```

#### `set_clue(clue: ClueState) -> None`

设置线索。

```python
from cozy_world.ledger.models import ClueState

clue = ClueState(
    clue_id="fingerprint",
    location_id="desk",
    reveals=["Linda touched the murder weapon"],
    min_skill=0.8
)
ledger.set_clue(clue)
```

#### `mark_clue_discovered(clue_id: str, by: str) -> bool`

标记线索被发现。

```python
success = ledger.mark_clue_discovered("bloody_letter", "emma")
# → True
```

#### `clues_at(location_id: str) -> list[ClueState]`

获取某位置的所有线索。

```python
clues = ledger.clues_at("office")
# → [ClueState(...), ...]
```

### 探索追踪 (认知地图)

#### `get_explored_locations(entity_id: str) -> set[str]`

获取实体已探索的所有位置。

| 参数 | 类型 | 说明 |
|------|------|------|
| `entity_id` | `str` | 实体 ID |

| 返回值 | 类型 | 说明 |
|--------|------|------|
| 位置集合 | `set[str]` | 已探索位置 ID 集合（副本） |

```python
explored = ledger.get_explored_locations("emma")
# → {"lobby", "office", "reading_room"}
```

#### `add_explored_location(entity_id: str, location_id: str) -> bool`

记录实体探索了某位置。

| 参数 | 类型 | 说明 |
|------|------|------|
| `entity_id` | `str` | 实体 ID |
| `location_id` | `str` | 位置 ID |

| 返回值 | 类型 | 说明 |
|--------|------|------|
| 是否新发现 | `bool` | True 表示首次探索，False 表示已探索过 |

```python
is_new = ledger.add_explored_location("emma", "kitchen")
# → True (首次探索)

is_new = ledger.add_explored_location("emma", "kitchen")
# → False (已探索过)
```

#### `has_explored(entity_id: str, location_id: str) -> bool`

检查实体是否已探索某位置。

```python
has = ledger.has_explored("emma", "office")
# → True
```

#### `clear_exploration(entity_id: str) -> None`

清除实体的所有探索记录（如失忆效果）。

```python
ledger.clear_exploration("emma")
```

### 环境状态

#### `weather` 属性

获取/设置天气。

```python
from cozy_world.ledger.models import Weather

ledger.weather = Weather.RAINY
current = ledger.weather
# → Weather.RAINY
```

可选值：`CLEAR`, `CLOUDY`, `RAINY`, `HEAVY_RAIN`, `FOGGY`, `SNOWY`

#### `current_time` 属性

获取/设置当前时间。

```python
from datetime import datetime

ledger.current_time = datetime(2024, 3, 15, 14, 30)
```

#### `time_of_day` 属性（只读）

获取时段。

```python
tod = ledger.time_of_day
# → TimeOfDay.AFTERNOON
```

可选值：`DAWN`, `MORNING`, `NOON`, `AFTERNOON`, `EVENING`, `NIGHT`, `MIDNIGHT`

---

## SimulationService - 模拟服务

SimulationService 处理所有写操作：移动、物品操作、门操作、线索发现等。

### 初始化

```python
sim = SimulationService(atlas, ledger)
```

### 返回值类型

所有方法返回 `SimulationResult`:

```python
class SimulationResult:
    success: bool      # 操作是否成功
    message: str       # 结果消息
    data: dict         # 附加数据
```

### 实体移动

#### `move_entity(entity_id, to_location, position=None, activity=None) -> SimulationResult`

移动实体到新位置。

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `entity_id` | `str` | ✅ | 实体 ID |
| `to_location` | `str` | ✅ | 目标位置 ID |
| `position` | `Coord` | ❌ | 精确坐标，默认使用位置中心 |
| `activity` | `str` | ❌ | 实体在新位置的活动 |

| 返回值字段 | 类型 | 说明 |
|------------|------|------|
| `success` | `bool` | 是否成功 |
| `data.from_location` | `str` | 原位置 |
| `data.to_location` | `str` | 新位置 |
| `data.is_new_discovery` | `bool` | 是否首次探索该位置 |

```python
result = sim.move_entity("emma", "office", activity="searching")
# → SimulationResult(
#     success=True,
#     message="Moved emma to office",
#     data={"from_location": "lobby", "to_location": "office", "is_new_discovery": True}
# )
```

移动时会自动记录探索（认知地图）。`is_new_discovery` 表示是否首次到达该位置。

#### `set_entity_activity(entity_id, activity) -> SimulationResult`

更新实体活动状态。

```python
result = sim.set_entity_activity("emma", "reading documents")
# → SimulationResult(success=True, message="emma is now reading documents")
```

#### `remove_entity(entity_id) -> SimulationResult`

从世界中移除实体。

```python
result = sim.remove_entity("emma")
```

### 物品操作

#### `place_item(item_id, name, location_id, position=None, is_hidden=False, discovery_skill=0.0) -> SimulationResult`

在世界中放置新物品。

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `item_id` | `str` | ✅ | 物品 ID |
| `name` | `str` | ✅ | 物品名称 |
| `location_id` | `str` | ✅ | 放置位置 |
| `position` | `Coord` | ❌ | 精确坐标 |
| `is_hidden` | `bool` | ❌ | 是否隐藏 |
| `discovery_skill` | `float` | ❌ | 发现所需技能 (0.0-1.0) |

```python
result = sim.place_item(
    item_id="secret_note",
    name="Crumpled Note",
    location_id="office",
    is_hidden=True,
    discovery_skill=0.6
)
```

#### `move_item_to_location(item_id, location_id, position=None) -> SimulationResult`

移动物品到位置。

```python
result = sim.move_item_to_location("notebook", "lobby")
```

#### `move_item_to_container(item_id, container_id) -> SimulationResult`

将物品放入容器。

```python
result = sim.move_item_to_container("notebook", "desk")
```

#### `give_item_to_entity(item_id, entity_id) -> SimulationResult`

将物品交给实体。

```python
result = sim.give_item_to_entity("office_key", "emma")
```

#### `mark_item_examined(item_id, by) -> SimulationResult`

标记物品被检查过。

```python
result = sim.mark_item_examined("notebook", "emma")
```

### 门操作

#### `open_door(door_id, entity_id) -> SimulationResult`

打开门（检查是否锁定）。

| 参数 | 类型 | 说明 |
|------|------|------|
| `door_id` | `str` | 门 ID |
| `entity_id` | `str` | 操作者 ID |

```python
result = sim.open_door("door_lobby_office", "emma")
# 如果门锁定:
# → SimulationResult(success=False, message="Door door_lobby_office is locked")
```

#### `close_door(door_id, entity_id) -> SimulationResult`

关闭门。

```python
result = sim.close_door("door_lobby_office", "emma")
```

#### `lock_door(door_id, entity_id, key_id=None) -> SimulationResult`

锁定门（检查钥匙）。

| 参数 | 类型 | 说明 |
|------|------|------|
| `door_id` | `str` | 门 ID |
| `entity_id` | `str` | 操作者 ID |
| `key_id` | `str` | 钥匙 ID（可选，自动检查） |

```python
# 实体必须持有正确的钥匙
result = sim.lock_door("door_lobby_office", "librarian")
# 如果没有钥匙:
# → SimulationResult(success=False, message="Need key office_key to lock door_lobby_office")
```

#### `unlock_door(door_id, entity_id, key_id=None) -> SimulationResult`

解锁门（检查钥匙）。

```python
result = sim.unlock_door("door_lobby_office", "librarian")
```

#### `can_pass_through_door(door_id) -> bool`

检查门是否可通过（开启且未锁）。

```python
can_pass = sim.can_pass_through_door("door_lobby_office")
# → True
```

### 线索操作

#### `inject_clue(clue_id, location_id, reveals, min_skill=0.3) -> SimulationResult`

注入线索到世界。

| 参数 | 类型 | 说明 |
|------|------|------|
| `clue_id` | `str` | 线索 ID |
| `location_id` | `str` | 位置 ID |
| `reveals` | `list[str]` | 揭示的信息列表 |
| `min_skill` | `float` | 发现所需最低技能 |

```python
result = sim.inject_clue(
    clue_id="blood_stain",
    location_id="office",
    reveals=["Someone was injured here", "The blood is fresh"],
    min_skill=0.4
)
```

#### `discover_clue(clue_id, by) -> SimulationResult`

发现线索。

| 返回值字段 | 类型 | 说明 |
|------------|------|------|
| `data.reveals` | `list[str]` | 揭示的信息 |

```python
result = sim.discover_clue("blood_stain", "emma")
# → SimulationResult(
#     success=True,
#     data={"reveals": ["Someone was injured here", "The blood is fresh"]}
# )
```

#### `process_discoveries(entity_id, clue_ids) -> list[SimulationResult]`

批量处理线索发现。

```python
results = sim.process_discoveries("emma", ["clue1", "clue2", "clue3"])
```

### 环境操作

#### `set_weather(weather) -> SimulationResult`

设置天气。

```python
result = sim.set_weather("rainy")
# 可选值: "clear", "cloudy", "rainy", "heavy_rain", "foggy", "snowy"
```

#### `advance_time(minutes) -> SimulationResult`

推进时间。

| 返回值字段 | 类型 | 说明 |
|------------|------|------|
| `data.time_of_day` | `str` | 新的时段 |

```python
result = sim.advance_time(30)
# → SimulationResult(
#     success=True,
#     message="Time is now 2024-03-15 15:00:00",
#     data={"time_of_day": "afternoon"}
# )

---

## CollapseService - 坍缩服务

CollapseService 实现"薛定谔容器"模式：容器内容在首次检查时才生成（坍缩）。

### 初始化

```python
collapse = CollapseService(atlas, ledger)
```

### 容器检查

#### `examine_container(container_id, examiner_id, location_id) -> ContainerDetail | None`

检查容器内容（首次检查触发坍缩）。

| 参数 | 类型 | 说明 |
|------|------|------|
| `container_id` | `str` | 容器 ID |
| `examiner_id` | `str` | 检查者 ID |
| `location_id` | `str` | 当前位置 ID |

| 返回值 | 类型 | 说明 |
|--------|------|------|
| 容器详情 | `ContainerDetail \| None` | 容器内容描述 |

```python
detail = collapse.examine_container("desk", "emma", "office")
# 首次检查 → 生成内容并记录
# 再次检查 → 返回相同内容

# → ContainerDetail(
#     container_id="desk",
#     description="A sturdy oak desk with brass handles",
#     surface_items=["desk lamp", "pen holder"],
#     inside_items=["stack of papers", "old photograph"],
#     evidence_found=["poison_bottle"]  # 如果有证据蓝图
# )
```

### 空间预算

#### `get_room_spatial_budget(room_id) -> SpatialBudget`

获取房间的空间预算（容器容量使用情况）。

| 返回值字段 | 类型 | 说明 |
|------------|------|------|
| `total_capacity` | `int` | 总容量 |
| `used_capacity` | `int` | 已使用容量 |
| `containers` | `dict` | 各容器详情 |

```python
budget = collapse.get_room_spatial_budget("office")
# → SpatialBudget(
#     total_capacity=39,
#     used_capacity=5,
#     containers={
#         "desk": {"capacity": 8, "used": 3},
#         "bookshelf": {"capacity": 20, "used": 2},
#         "filing_cabinet": {"capacity": 11, "used": 0}
#     }
# )
```

### 证据蓝图

#### `get_evidence_blueprint(evidence_id) -> EvidenceBlueprint | None`

获取证据蓝图（剧情必需物品的约束）。

```python
blueprint = collapse.get_evidence_blueprint("poison_bottle")
# → EvidenceBlueprint(
#     evidence_id="poison_bottle",
#     required_in="desk_drawer_bottom",
#     must_contain=["small glass bottle", "residue"],
#     discoverable_facts=["The poison was purchased recently"]
# )
```

---

## NavigationService - 导航服务

NavigationService 提供完整的路线规划功能，支持跨建筑导航和门状态感知。

### 初始化

```python
from cozy_world import NavigationService
from cozy_world.engine.navigation import PathStrategy

nav = NavigationService(atlas, ledger)
```

### 路线规划

#### `find_route(from_location, to_location, strategy=PathStrategy.SHORTEST, check_doors=True) -> NavigationResult`

查找两点之间的路线。

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `from_location` | `str` | - | 起点位置 ID |
| `to_location` | `str` | - | 终点位置 ID |
| `strategy` | `PathStrategy` | `SHORTEST` | 路径策略 |
| `check_doors` | `bool` | `True` | 是否检查门状态 |

**路径策略 (PathStrategy)**:
- `SHORTEST`: 最短距离
- `FEWEST_DOORS`: 最少经过门
- `AVOID_LOCKED`: 避开锁定的门

| 返回值字段 | 类型 | 说明 |
|------------|------|------|
| `success` | `bool` | 是否找到路径 |
| `from_location` | `str` | 起点 |
| `to_location` | `str` | 终点 |
| `steps` | `list[NavigationStep]` | 导航步骤列表 |
| `total_distance` | `float` | 总距离（米） |
| `doors_to_pass` | `int` | 需经过的门数 |
| `locked_doors` | `list[str]` | 锁定的门列表 |
| `error` | `str \| None` | 错误信息 |
| `path` | `list[str]` | 路径位置列表（属性） |

**NavigationStep 字段**:
| 字段 | 类型 | 说明 |
|------|------|------|
| `from_location` | `str` | 起点 |
| `to_location` | `str` | 终点 |
| `action` | `str` | 动作类型 |
| `distance` | `float` | 距离 |
| `door_id` | `str \| None` | 门 ID |
| `description` | `str` | 中文描述 |

**动作类型 (action)**:
- `walk`: 步行
- `enter_building`: 进入建筑
- `exit_building`: 离开建筑
- `open_door`: 开门
- `unlock_door`: 解锁门

```python
result = nav.find_route("reading_room", "kitchen")

if result.success:
    print(result.describe())
    # 从 reading_room 到 kitchen:
    #   1. 穿过 door_lobby_reading 进入 Lobby
    #   2. 离开建筑，前往 Maple Creek Public Library
    #   3. 步行到 Town Square (15.0m)
    #   4. 步行到 Betty's Cozy Cafe (12.0m)
    #   5. 进入 Dining Area
    #   6. 穿过 door_dining_kitchen 进入 Kitchen
    # 总距离: 34.5m, 经过 2 道门

    # 获取路径位置列表
    print(result.path)
    # → ["reading_room", "lobby", "library", "town_square", "cafe", "dining_area", "kitchen"]

    # 遍历步骤
    for step in result.steps:
        print(f"{step.action}: {step.from_location} → {step.to_location}")
else:
    print(f"无法到达: {result.error}")
```

#### 使用不同策略

```python
# 避开锁定的门
result = nav.find_route("office", "kitchen", strategy=PathStrategy.AVOID_LOCKED)

# 最少经过门
result = nav.find_route("office", "kitchen", strategy=PathStrategy.FEWEST_DOORS)
```

### 可达性查询

#### `get_reachable_locations(from_location, max_distance=None, include_locked=False) -> list[tuple[str, float]]`

获取从某位置可到达的所有位置。

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `from_location` | `str` | - | 起点位置 ID |
| `max_distance` | `float \| None` | `None` | 最大距离限制 |
| `include_locked` | `bool` | `False` | 是否包含需要钥匙的位置 |

| 返回值 | 类型 | 说明 |
|--------|------|------|
| 位置列表 | `list[tuple[str, float]]` | (位置ID, 距离) 按距离排序 |

```python
# 获取所有可达位置
reachable = nav.get_reachable_locations("lobby")
# → [("office", 3.0), ("reading_room", 5.0), ("library", 7.0), ...]

# 限制距离
nearby = nav.get_reachable_locations("lobby", max_distance=10.0)
# → [("office", 3.0), ("reading_room", 5.0)]

# 包含需要钥匙的位置
all_locations = nav.get_reachable_locations("lobby", include_locked=True)
```

#### `get_nearby_locations(from_location, radius=20.0) -> list[tuple[str, float]]`

获取附近位置（便捷方法）。

```python
nearby = nav.get_nearby_locations("lobby", radius=15.0)
```

#### `can_reach(from_location, to_location, check_locked=True) -> tuple[bool, str | None]`

检查是否可以到达目标。

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `from_location` | `str` | - | 起点 |
| `to_location` | `str` | - | 终点 |
| `check_locked` | `bool` | `True` | 是否检查锁定的门 |

| 返回值 | 类型 | 说明 |
|--------|------|------|
| `(can_reach, reason)` | `tuple[bool, str \| None]` | 是否可达及原因 |

```python
can, reason = nav.can_reach("lobby", "kitchen")
if can:
    print("可以到达")
else:
    print(f"无法到达: {reason}")
    # → "无法到达: 需要钥匙: door_lobby_office"

---

## PerceptionPipeline - 感知管线

PerceptionPipeline 提供主观感知功能，根据观察者的技能、知识和环境条件生成不同的观察结果。

### 初始化

```python
from cozy_world import PerceptionPipeline, ObserverContext
from cozy_world.perception.filters import EnvironmentalFilter, SkillFilter

# 基础初始化
perception = PerceptionPipeline(atlas, ledger)

# 带滤镜链
perception = PerceptionPipeline(atlas, ledger, filters=[
    EnvironmentalFilter(atlas, ledger),
    SkillFilter(atlas, ledger),
])
```

### 观察者上下文

#### `ObserverContext` - 观察者上下文

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `entity_id` | `str` | ✅ | 观察者 ID |
| `position` | `Coord` | ✅ | 观察者位置 |
| `investigation_skill` | `float` | ❌ | 调查技能 (0.0-1.0)，默认 0.5 |
| `knowledge` | `list[str]` | ❌ | 已知信息列表 |
| `suspicions` | `list[str]` | ❌ | 怀疑对象列表 |
| `emotional_state` | `str` | ❌ | 情绪状态 |

```python
context = ObserverContext(
    entity_id="emma",
    position=atlas.get_center("office"),
    investigation_skill=0.9,
    knowledge=["victim was poisoned", "Linda had motive"],
    suspicions=["linda"],
    emotional_state="focused"
)
```

### 渲染感知

#### `render(context) -> SubjectiveView`

渲染主观视角。

| 参数 | 类型 | 说明 |
|------|------|------|
| `context` | `ObserverContext` | 观察者上下文 |

| 返回值 | 类型 | 说明 |
|--------|------|------|
| 主观视角 | `SubjectiveView` | 观察结果 |

**SubjectiveView 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| `observer_id` | `str` | 观察者 ID |
| `location_id` | `str` | 当前位置 |
| `timestamp` | `datetime` | 观察时间 |
| `observations` | `list[Observation]` | 观察列表 |
| `entities_visible` | `list[str]` | 可见实体 |
| `items_visible` | `list[str]` | 可见物品 |
| `clues_found` | `list[str]` | 发现的线索 |
| `ambient_sounds` | `list[str]` | 环境声音 |
| `ambient_smells` | `list[str]` | 环境气味 |
| `lighting` | `str` | 光线条件 |
| `narrative` | `str` | 叙事描述 |

**Observation 字段**:

| 字段 | 类型 | 说明 |
|------|------|------|
| `sense` | `SenseType` | 感知类型 (VISUAL/AUDITORY/OLFACTORY) |
| `source_id` | `str` | 来源 ID |
| `source_type` | `str` | 来源类型 (entity/item/clue/ambient) |
| `raw` | `str` | 原始观察 |
| `interpreted` | `str` | 解读后的观察 |
| `confidence` | `float` | 置信度 (0.0-1.0) |
| `is_significant` | `bool` | 是否重要 |

```python
view = perception.render(context)

# 基本信息
print(f"位置: {view.location_id}")
print(f"光线: {view.lighting}")

# 可见对象
print(f"可见实体: {view.entities_visible}")
print(f"可见物品: {view.items_visible}")
print(f"发现线索: {view.clues_found}")

# 多模态感知
print(f"环境声音: {view.ambient_sounds}")
print(f"环境气味: {view.ambient_smells}")

# 叙事描述
print(view.narrative)

# 遍历观察
for obs in view.observations:
    print(f"[{obs.sense.value}] {obs.interpreted} (置信度: {obs.confidence:.1%})")
```

### 罗生门效应示例

同一场景，不同观察者看到不同内容：

```python
# 侦探 Emma - 高技能，有背景知识
emma_ctx = ObserverContext(
    entity_id="emma",
    position=atlas.get_center("office"),
    investigation_skill=0.9,
    knowledge=["victim was poisoned"],
    suspicions=["linda"],
)
emma_view = perception.render(emma_ctx)
# → 注意到细微线索，解读证据含义

# 普通访客 - 低技能，无背景
visitor_ctx = ObserverContext(
    entity_id="visitor",
    position=atlas.get_center("office"),
    investigation_skill=0.2,
)
visitor_view = perception.render(visitor_ctx)
# → 只看到表面现象，错过重要细节

# 比较结果
print(f"Emma 发现线索: {len(emma_view.clues_found)}")
print(f"访客发现线索: {len(visitor_view.clues_found)}")
```

### 滤镜系统

#### 内置滤镜

| 滤镜 | 说明 |
|------|------|
| `EnvironmentalFilter` | 根据光线、天气调整观察 |
| `SkillFilter` | 根据技能过滤观察 |
| `PhysicalFilter` | 物理遮挡、距离衰减 |

```python
from cozy_world.perception.filters import (
    EnvironmentalFilter,
    SkillFilter,
    PhysicalFilter
)

pipeline = PerceptionPipeline(atlas, ledger, filters=[
    PhysicalFilter(atlas, ledger),      # 先处理物理遮挡
    EnvironmentalFilter(atlas, ledger), # 再处理环境影响
    SkillFilter(atlas, ledger),         # 最后根据技能过滤
])
```

---

## ExplorationService - 探索服务

ExplorationService 处理"角色知道什么"的问题，实现认知地图系统：
- 角色不会立刻知道建筑的所有布局
- 需要探索才能发现新区域
- 认知地图记录已发现的位置

### 初始化

```python
from cozy_world import ExplorationService

exploration = ExplorationService(atlas, ledger)
```

### 可见性查询

#### `get_visible_layout(observer_id, location_id) -> VisibleLayout`

获取从当前位置能看到的布局信息。

| 参数 | 类型 | 说明 |
|------|------|------|
| `observer_id` | `str` | 观察者 ID（用于查询记忆） |
| `location_id` | `str` | 当前位置 ID |

| 返回值 | 类型 | 说明 |
|--------|------|------|
| 布局信息 | `VisibleLayout` | 分层的位置信息 |

```python
layout = exploration.get_visible_layout("emma", "lobby")

# 当前位置的完整信息
print(layout.current_room)
# → {"id": "lobby", "name": "Lobby", "containers": [...], "doors": [...]}

# 可见的相邻位置（通过门能看到）
print(layout.visible_adjacent)
# → [{"id": "office", "name": "Office", "door": {...}, "visibility": "partial"}, ...]

# 已知但当前不可见的位置（记忆）
print(layout.known_locations)
# → [{"id": "reading_room", "name": "Reading Room", "visibility": "memory"}, ...]

# 公开信息（建筑名称等）
print(layout.public_info)
# → {"building_id": "library", "building_name": "Maple Creek Public Library"}
```

#### `what_can_i_see(observer_id, location_id) -> dict`

简化接口：我能看到什么？返回 Agent 友好的字典。

```python
view = exploration.what_can_i_see("emma", "lobby")
# → {
#     "current_location": {"id": "lobby", "name": "Lobby", "details": {...}},
#     "visible_exits": [
#         {"id": "office", "name": "Office", "door": {...}, "can_see_inside": True},
#         ...
#     ],
#     "remembered_locations": [{"id": "reading_room", "name": "Reading Room"}, ...],
#     "building": "Maple Creek Public Library"
# }
```

### 公开信息查询

#### `get_building_public_info(building_id) -> dict | None`

获取建筑的公开信息（不需要进入就能知道的）。

```python
info = exploration.get_building_public_info("library")
# → {"id": "library", "name": "Maple Creek Public Library", "has_entrance": True}
# 注意：不包含内部房间信息！
```

#### `get_area_public_info(area_id) -> dict | None`

获取户外区域的公开信息。

```python
info = exploration.get_area_public_info("town_square")
# → {"id": "town_square", "name": "Town Square", "surface": "cobblestone"}
```

### 探索记录

#### `discover_location(observer_id, location_id) -> bool`

记录发现新位置。通常由 `SimulationService.move_entity` 自动调用。

```python
is_new = exploration.discover_location("emma", "kitchen")
# → True (首次发现)
```

### VisibleLayout 数据结构

```python
@dataclass
class VisibleLayout:
    observer_location: str           # 观察者位置 ID
    observer_location_name: str      # 观察者位置名称
    current_room: dict | None        # 当前位置完整信息
    visible_adjacent: list[dict]     # 可见的相邻位置
    known_locations: list[dict]      # 已知但不可见的位置（记忆）
    public_info: dict                # 公开信息

    def get_all_known_room_ids(self) -> list[str]:
        """获取所有已知房间 ID"""
```

---

## 错误码与事件系统

### SimulationErrorCode - 错误码

结构化错误码用于精确识别操作失败原因。

```python
from cozy_world import SimulationErrorCode

class SimulationErrorCode(Enum):
    # 成功
    OK = "ok"

    # 实体相关
    ENTITY_NOT_FOUND = "entity_not_found"
    ENTITY_ALREADY_EXISTS = "entity_already_exists"

    # 位置相关
    LOCATION_NOT_FOUND = "location_not_found"
    LOCATION_NOT_ADJACENT = "location_not_adjacent"

    # 门相关
    DOOR_NOT_FOUND = "door_not_found"
    DOOR_LOCKED = "door_locked"
    DOOR_ALREADY_OPEN = "door_already_open"
    DOOR_ALREADY_CLOSED = "door_already_closed"
    KEY_REQUIRED = "key_required"

    # 物品相关
    ITEM_NOT_FOUND = "item_not_found"
    CONTAINER_NOT_FOUND = "container_not_found"
    CONTAINER_FULL = "container_full"
    CONTAINER_LOCKED = "container_locked"

    # 线索相关
    CLUE_NOT_FOUND = "clue_not_found"
    CLUE_ALREADY_DISCOVERED = "clue_already_discovered"

    # 通用
    INVALID_OPERATION = "invalid_operation"
```

使用示例：

```python
result = sim.move_entity("emma", "office")
if not result.ok:
    if result.error_code == SimulationErrorCode.DOOR_LOCKED:
        print("门锁着，需要钥匙")
    elif result.error_code == SimulationErrorCode.LOCATION_NOT_ADJACENT:
        print("位置不相邻，无法直接移动")
```

### EventType - 事件类型

```python
from cozy_world import EventType

class EventType(Enum):
    # 移动事件
    ENTITY_MOVED = "entity_moved"
    ENTITY_ENTERED = "entity_entered"
    ENTITY_LEFT = "entity_left"

    # 门事件
    DOOR_OPENED = "door_opened"
    DOOR_CLOSED = "door_closed"
    DOOR_LOCKED = "door_locked"
    DOOR_UNLOCKED = "door_unlocked"

    # 发现事件
    CLUE_DISCOVERED = "clue_discovered"
    EVIDENCE_DISCOVERED = "evidence_discovered"
    LOCATION_EXPLORED = "location_explored"

    # 容器事件
    CONTAINER_OPENED = "container_opened"
    CONTAINER_COLLAPSED = "container_collapsed"

    # 物品事件
    ITEM_PICKED_UP = "item_picked_up"
    ITEM_DROPPED = "item_dropped"
    ITEM_PLACED = "item_placed"
```

### WorldEvent - 世界事件

```python
from cozy_world import WorldEvent

@dataclass
class WorldEvent:
    event_type: EventType
    timestamp: datetime
    actor_id: str | None      # 触发事件的实体
    location_id: str | None   # 事件发生位置
    data: dict                # 事件相关数据
```

SimulationResult 包含事件列表：

```python
result = sim.move_entity("emma", "office")
for event in result.events:
    print(f"{event.event_type}: {event.data}")
# → EventType.ENTITY_LEFT: {"from": "lobby"}
# → EventType.ENTITY_ENTERED: {"to": "office"}
# → EventType.LOCATION_EXPLORED: {"location": "office"}  # 如果是首次
```

---

## 数据模型

### 核心类型

#### `Coord` - 坐标

```python
from cozy_world.core.types import Coord

coord = Coord(x=10.5, y=20.3)
distance = coord.distance_to(other_coord)
```

#### `Polygon` - 多边形

```python
from cozy_world.core.types import Polygon

polygon = Polygon(vertices=[
    Coord(x=0, y=0),
    Coord(x=10, y=0),
    Coord(x=10, y=10),
    Coord(x=0, y=10),
])
contains = polygon.contains(Coord(x=5, y=5))  # → True
center = polygon.centroid()
```

### Atlas 模型

#### `Region` - 区域

```python
class Region:
    region_id: str
    name: str
    buildings: dict[str, Building]
    outdoor_areas: dict[str, OutdoorArea]
    connections: list[Connection]
    doors: dict[str, DoorDef]
```

#### `Building` - 建筑

```python
class Building:
    id: str
    name: str
    building_type: str
    boundary: Polygon
    entrance_coord: Coord | None
    rooms: dict[str, Room]
```

#### `Room` - 房间

```python
class Room:
    id: str
    name: str
    room_type: str
    boundary: Polygon
    connected_rooms: frozenset[str]
    containers: dict[str, ContainerDef]
    typical_sounds: list[str]
    typical_smells: list[str]
```

#### `DoorDef` - 门定义

```python
class DoorDef:
    door_id: str
    from_room: str
    to_room: str
    can_lock: bool = False
    lock_key_id: str | None = None
```

#### `ContainerDef` - 容器定义

```python
class ContainerDef:
    container_id: str
    name: str
    container_type: str
    item_capacity: int = 5
    surface_capacity: int = 3
    can_lock: bool = False
    search_difficulty: float = 0.0
```

### Ledger 模型

#### `EntityState` - 实体状态

```python
class EntityState:
    entity_id: str
    location_id: str
    position: Coord
    activity: str | None = None
    arrived_at: datetime | None = None
```

#### `ItemState` - 物品状态

```python
class ItemState:
    item_id: str
    name: str
    location_id: str | None = None    # 在位置
    container_id: str | None = None   # 在容器
    held_by: str | None = None        # 被持有
    position: Coord | None = None
    is_hidden: bool = False
    discovery_skill: float = 0.0
    examined_by: list[str] = []
```

> 注意：`location_id`、`container_id`、`held_by` 互斥，物品只能在一个地方。

#### `DoorState` - 门状态

```python
class DoorState:
    door_id: str
    is_open: bool = True
    is_locked: bool = False
```

#### `ContainerState` - 容器状态

```python
class ContainerState:
    container_id: str
    is_open: bool = False
    contents_collapsed: bool = False
```

#### `ClueState` - 线索状态

```python
class ClueState:
    clue_id: str
    location_id: str
    reveals: list[str]
    min_skill: float = 0.3
    discovered_by: list[str] = []
```

#### `EvidenceBlueprint` - 证据蓝图

```python
class EvidenceBlueprint:
    evidence_id: str
    required_in: str              # 必须出现的容器
    must_contain: list[str]       # 必须包含的元素
    discoverable_facts: list[str] # 可发现的事实
```

### 枚举类型

#### `Weather` - 天气

```python
class Weather(str, Enum):
    CLEAR = "clear"
    CLOUDY = "cloudy"
    RAINY = "rainy"
    HEAVY_RAIN = "heavy_rain"
    FOGGY = "foggy"
    SNOWY = "snowy"
```

#### `TimeOfDay` - 时段

```python
class TimeOfDay(str, Enum):
    DAWN = "dawn"           # 5:00-7:00
    MORNING = "morning"     # 7:00-12:00
    NOON = "noon"           # 12:00-13:00
    AFTERNOON = "afternoon" # 13:00-17:00
    EVENING = "evening"     # 17:00-20:00
    NIGHT = "night"         # 20:00-24:00
    MIDNIGHT = "midnight"   # 0:00-5:00
```

#### `SenseType` - 感知类型

```python
class SenseType(str, Enum):
    VISUAL = "visual"
    AUDITORY = "auditory"
    OLFACTORY = "olfactory"
```

### 快照模型 (Snapshot Models)

快照模型用于感知层返回的只读数据视图。

#### `EntitySnapshot` - 实体快照

```python
from cozy_world import EntitySnapshot

@dataclass
class EntitySnapshot:
    entity_id: str
    name: str
    location_id: str
    activity: str | None
    visible: bool = True
    confidence: float = 1.0  # 观察置信度
```

#### `ItemSnapshot` - 物品快照

```python
from cozy_world import ItemSnapshot

@dataclass
class ItemSnapshot:
    item_id: str
    name: str
    location_type: str  # "room", "container", "held"
    location_id: str
    is_hidden: bool
    visible: bool = True
    confidence: float = 1.0
```

#### `ContainerSnapshot` - 容器快照

```python
from cozy_world import ContainerSnapshot

@dataclass
class ContainerSnapshot:
    container_id: str
    name: str
    container_type: str
    is_open: bool
    is_locked: bool
    contents_visible: bool  # 是否能看到内容
    item_count: int | None  # 可见物品数量
```

#### `ClueSnapshot` - 线索快照

```python
from cozy_world import ClueSnapshot

@dataclass
class ClueSnapshot:
    clue_id: str
    location_id: str
    visible: bool
    discovered: bool
    reveals: list[str] | None  # 只有发现后才可见
```

### DirectorContext - 导演上下文

DirectorContext 用于 CollapseService，提供叙事控制。

```python
from cozy_world import DirectorContext

@dataclass
class DirectorContext:
    """导演上下文 - 控制坍缩生成的叙事参数"""

    # 当前剧情阶段
    plot_stage: str = "investigation"  # "setup", "investigation", "climax", "resolution"

    # 紧张度 (0.0-1.0)
    tension_level: float = 0.5

    # 已发现的关键线索
    discovered_clues: list[str] = field(default_factory=list)

    # 嫌疑人列表
    suspects: list[str] = field(default_factory=list)

    # 叙事提示
    narrative_hints: list[str] = field(default_factory=list)

    # 禁止生成的内容
    forbidden_elements: list[str] = field(default_factory=list)
```

使用示例：

```python
from cozy_world import CollapseService, DirectorContext

collapse = CollapseService(atlas, ledger)

# 创建导演上下文
director = DirectorContext(
    plot_stage="investigation",
    tension_level=0.7,
    discovered_clues=["torn_letter", "muddy_footprints"],
    suspects=["linda", "robert"],
    narrative_hints=["暗示办公室曾有争吵"],
    forbidden_elements=["直接揭示凶手身份"],
)

# 带上下文的坍缩
detail = collapse.examine_container(
    "desk_drawer",
    examiner_id="emma",
    location_id="office",
    director_context=director,
)
```

---

## 完整示例

### 游戏循环示例

```python
from cozy_world import (
    Atlas, Ledger,
    SimulationService, CollapseService, NavigationService,
    PerceptionPipeline, ObserverContext, ExplorationService
)

# 1. 初始化
atlas = Atlas.from_json("examples/maple_creek/atlas.json")
ledger = Ledger.from_json("examples/maple_creek/ledger.json")

sim = SimulationService(atlas, ledger)
collapse = CollapseService(atlas, ledger)
nav = NavigationService(atlas, ledger)
perception = PerceptionPipeline(atlas, ledger)
exploration = ExplorationService(atlas, ledger)

# 2. 移动角色 (自动记录探索)
result = sim.move_entity("emma", "lobby", activity="looking around")
print(f"首次到达: {result.data.get('is_new_discovery')}")

# 3. 查看能看到什么 (认知地图)
visible = exploration.what_can_i_see("emma", "lobby")
print(f"可见出口: {[e['name'] for e in visible['visible_exits']]}")

# 4. 规划路线
route = nav.find_route("lobby", "office")
if route.success:
    print(route.describe())

    # 沿路线移动
    for step in route.steps:
        if step.action == "open_door":
            sim.open_door(step.door_id, "emma")
        sim.move_entity("emma", step.to_location)

# 5. 感知环境
context = ObserverContext(
    entity_id="emma",
    position=atlas.get_center("office"),
    investigation_skill=0.8,
)
view = perception.render(context)

print(f"看到: {view.entities_visible}")
print(f"物品: {view.items_visible}")
print(f"线索: {view.clues_found}")

# 5. 发现线索
for clue_id in view.clues_found:
    result = sim.discover_clue(clue_id, "emma")
    if result.success:
        print(f"发现: {result.data['reveals']}")

# 6. 检查容器 (薛定谔坍缩)
detail = collapse.examine_container("desk", "emma", "office")
print(f"桌面物品: {detail.surface_items}")
print(f"抽屉物品: {detail.inside_items}")

# 7. 保存状态
ledger.to_json("save/game_state.json")
```

---

## 版本信息

- 当前版本: `0.3.0`
- Python 要求: `>=3.10`
- 依赖: `pydantic>=2.0`
