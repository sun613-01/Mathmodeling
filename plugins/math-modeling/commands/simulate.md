---
name: modeling:simulate
description: 构建仿真+优化模型（适用于复杂调度、排队、物流等问题）
argument-hint: "[问题描述]"
---

# 构建仿真+优化模型

## 简介

针对复杂系统问题，构建离散事件仿真模型，并使用优化算法寻找最优参数。

适用于：
- 调度问题（车辆、人员、资源）
- 排队系统（医院、服务中心）
- 物流网络（配送、运输）
- 应急救援（灾害救援、医疗救治）

## 输入内容

<problem>
#$ARGUMENTS
</problem>

**如果上述内容为空，询问用户：** "请描述你的问题，包括：系统中有哪些实体？需要优化什么目标？有哪些约束条件？"

## 建模流程

### 第一步：系统分析

<thinking>
分析系统组成：
1. 实体（Entity）：系统中的对象（人、车、设备等）
2. 事件（Event）：状态变化的触发点
3. 资源（Resource）：有限的服务能力
4. 队列（Queue）：等待服务的实体
5. 决策点：需要做出选择的地方
</thinking>

输出系统分析表：

| 组件类型 | 名称 | 属性 | 行为 |
|---------|------|------|------|
| 实体 | | | |
| 事件 | | | |
| 资源 | | | |
| 队列 | | | |

### 第二步：确定优化目标

常见目标：
- 最大化：成功率、吞吐量、利用率
- 最小化：等待时间、成本、延误

目标函数设计：
```
f = w1 × 指标1 + w2 × 指标2 + w3 × 指标3
```

### 第三步：识别可调参数

| 参数名 | 含义 | 范围 | 类型 |
|--------|------|------|------|
| | | | 连续/离散/布尔 |

### 第四步：生成代码框架

生成以下文件：

1. **config.py** - 配置参数
2. **entities.py** - 实体定义
3. **simulation_engine.py** - 仿真引擎
4. **agent.py** - 调度智能体
5. **optimizer.py** - 参数优化
6. **main.py** - 主程序

### 第五步：使用 Jupyter 验证

利用 Claude 的 Jupyter MCP 工具：
1. 快速测试仿真逻辑
2. 可视化中间结果
3. 调试参数效果

## 代码模板

### config.py

```python
"""配置参数"""
from dataclasses import dataclass

@dataclass
class Config:
    # 仿真参数
    SIM_MAX_TIME: float = 10080  # 仿真时长（分钟）
    
    # 可调参数（优化目标）
    DISPATCH_THRESHOLD: float = 30.0
    MAX_WAIT_TIME: float = 60.0
    BATCH_SIZE: int = 5
    
    # 固定参数
    VEHICLE_SPEED: float = 60.0  # km/h
    SERVICE_TIME: float = 30.0   # 分钟
```

### entities.py

```python
"""实体定义"""
from dataclasses import dataclass
from enum import Enum

class EntityStatus(Enum):
    WAITING = "waiting"
    IN_SERVICE = "in_service"
    COMPLETED = "completed"

@dataclass
class Entity:
    id: str
    arrival_time: float
    status: EntityStatus = EntityStatus.WAITING
    
    # 时间记录
    service_start_time: float = None
    service_end_time: float = None

@dataclass
class Server:
    id: str
    capacity: int
    current_load: int = 0
    
    def is_available(self) -> bool:
        return self.current_load < self.capacity
```

### simulation_engine.py

```python
"""离散事件仿真引擎"""
import heapq
from typing import List, Dict, Callable

class Event:
    _counter = 0
    def __init__(self, time: float):
        self.time = time
        self.id = Event._counter
        Event._counter += 1
    
    def __lt__(self, other):
        return (self.time, self.id) < (other.time, other.id)

class SimulationEngine:
    def __init__(self):
        self.event_queue = []
        self.current_time = 0.0
        self.handlers = {}
        self.metrics = {}
    
    def register(self, event_type, handler):
        self.handlers[event_type] = handler
    
    def schedule(self, event):
        heapq.heappush(self.event_queue, event)
    
    def run(self, max_time=None):
        while self.event_queue:
            event = heapq.heappop(self.event_queue)
            if max_time and event.time > max_time:
                break
            self.current_time = event.time
            handler = self.handlers.get(type(event))
            if handler:
                new_events = handler(event)
                for e in (new_events or []):
                    self.schedule(e)
```

### optimizer.py

```python
"""参数优化"""
import json
from typing import Dict, Tuple

def objective(params: Dict, horizon: float) -> float:
    """目标函数"""
    from simulation_engine import run_simulation
    metrics = run_simulation(params, horizon)
    
    # 组合指标（越小越好）
    score = (
        -100 * metrics['success_rate'] +
        1.0 * metrics['avg_wait_time']
    )
    return score

def bayesian_optimize(n_iters: int = 20) -> Tuple[Dict, float]:
    """贝叶斯优化"""
    try:
        from skopt import gp_minimize
        from skopt.space import Real, Integer
        
        dimensions = [
            Real(10, 100, name='DISPATCH_THRESHOLD'),
            Real(30, 120, name='MAX_WAIT_TIME'),
            Integer(1, 10, name='BATCH_SIZE'),
        ]
        
        def obj(x):
            params = {
                'DISPATCH_THRESHOLD': x[0],
                'MAX_WAIT_TIME': x[1],
                'BATCH_SIZE': int(x[2]),
            }
            return objective(params, horizon=1440)
        
        result = gp_minimize(obj, dimensions, n_calls=n_iters)
        return dict(zip(['DISPATCH_THRESHOLD', 'MAX_WAIT_TIME', 'BATCH_SIZE'], result.x)), result.fun
        
    except ImportError:
        print("使用随机搜索")
        # 随机搜索备选...
```

## 输出

将代码保存到 `code/simulation/` 目录

## 生成后选项

1. **在 Jupyter 中测试** - 使用 Jupyter MCP 快速验证
2. **运行优化** - 执行参数优化
3. **可视化结果** - 生成图表
4. **导出结果** - 生成论文所需的表格和数据
