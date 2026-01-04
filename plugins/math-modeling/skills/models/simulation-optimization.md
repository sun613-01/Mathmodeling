# 仿真+优化模型技能

适用于复杂系统建模，需要通过仿真评估策略效果，再用优化算法寻找最优参数。

## 适用场景

- 调度问题（车辆调度、人员调度、资源调度）
- 排队系统（医院、服务中心、生产线）
- 物流网络（配送、运输、仓储）
- 应急救援（灾害救援、医疗救治）
- 交通仿真（信号控制、路径规划）

## 核心架构

```
┌─────────────────────────────────────────────────────────────┐
│                    仿真+优化系统架构                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │  实体层     │    │  智能体层   │    │  事件引擎   │     │
│  │  Entity     │◄──►│  Agent      │◄──►│  Engine     │     │
│  └─────────────┘    └─────────────┘    └─────────────┘     │
│         │                 │                   │             │
│         ▼                 ▼                   ▼             │
│  ┌─────────────────────────────────────────────────┐       │
│  │              仿真器 Simulator                    │       │
│  │  - 管理所有实体和智能体                          │       │
│  │  - 驱动事件循环                                  │       │
│  │  - 收集统计数据                                  │       │
│  └─────────────────────────────────────────────────┘       │
│                          │                                  │
│                          ▼                                  │
│  ┌─────────────────────────────────────────────────┐       │
│  │              优化器 Optimizer                    │       │
│  │  - 贝叶斯优化 / PSO / 遗传算法                   │       │
│  │  - 调用仿真器评估参数                            │       │
│  │  - 搜索最优参数组合                              │       │
│  └─────────────────────────────────────────────────┘       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 1. 离散事件仿真引擎

### 核心组件

```python
import heapq
from dataclasses import dataclass
from typing import List, Dict, Any, Optional, Callable
from enum import Enum

# ==================== 事件定义 ====================

class Event:
    """事件基类"""
    _id_counter = 0
    
    def __init__(self, time: float):
        self.time = time  # 事件发生时间
        self.id = Event._id_counter
        Event._id_counter += 1
    
    def __lt__(self, other):
        if self.time == other.time:
            return self.id < other.id
        return self.time < other.time

class EntityArriveEvent(Event):
    """实体到达事件"""
    def __init__(self, time: float, entity, location):
        super().__init__(time)
        self.entity = entity
        self.location = location

class ServiceStartEvent(Event):
    """服务开始事件"""
    def __init__(self, time: float, entity, server):
        super().__init__(time)
        self.entity = entity
        self.server = server

class ServiceCompleteEvent(Event):
    """服务完成事件"""
    def __init__(self, time: float, entity, server):
        super().__init__(time)
        self.entity = entity
        self.server = server

# ==================== 事件队列 ====================

class EventQueue:
    """优先队列，按时间排序"""
    
    def __init__(self):
        self.queue = []
    
    def put(self, event: Event):
        heapq.heappush(self.queue, event)
    
    def get(self) -> Event:
        return heapq.heappop(self.queue)
    
    def empty(self) -> bool:
        return len(self.queue) == 0

# ==================== 仿真引擎 ====================

class SimulationEngine:
    """离散事件仿真引擎"""
    
    def __init__(self):
        self.event_queue = EventQueue()
        self.current_time = 0.0
        self.event_handlers = {}
        self.statistics = {}
    
    def register_handler(self, event_type: type, handler: Callable):
        """注册事件处理器"""
        self.event_handlers[event_type] = handler
    
    def schedule_event(self, event: Event):
        """调度事件"""
        self.event_queue.put(event)
    
    def run(self, max_time: float = None):
        """运行仿真"""
        while not self.event_queue.empty():
            event = self.event_queue.get()
            
            if max_time and event.time > max_time:
                break
            
            self.current_time = event.time
            self._handle_event(event)
    
    def _handle_event(self, event: Event):
        """处理事件"""
        event_type = type(event)
        if event_type in self.event_handlers:
            new_events = self.event_handlers[event_type](event)
            if new_events:
                for e in new_events:
                    self.schedule_event(e)
```

## 2. 智能体（Agent）设计

### 调度智能体示例

```python
class DispatchAgent:
    """调度智能体 - 负责资源调度决策"""
    
    def __init__(self, config: Dict):
        self.config = config
        self.vehicles = []
        self.waiting_queue = []
    
    def on_request(self, request, current_time: float) -> List[Event]:
        """处理新请求"""
        events = []
        
        # 找到空闲车辆
        idle_vehicle = self._find_idle_vehicle()
        if idle_vehicle:
            # 计算最优路径
            route = self._plan_route(idle_vehicle, request)
            
            # 派遣车辆
            events.extend(self._dispatch_vehicle(idle_vehicle, route, current_time))
        else:
            # 加入等待队列
            self.waiting_queue.append(request)
        
        return events
    
    def on_vehicle_idle(self, vehicle, current_time: float) -> List[Event]:
        """车辆空闲时触发"""
        events = []
        
        if self.waiting_queue:
            # 取出优先级最高的请求
            request = self._get_highest_priority_request()
            route = self._plan_route(vehicle, request)
            events.extend(self._dispatch_vehicle(vehicle, route, current_time))
        
        return events
    
    def _find_idle_vehicle(self):
        """查找空闲车辆"""
        for v in self.vehicles:
            if v.status == 'IDLE':
                return v
        return None
    
    def _plan_route(self, vehicle, request):
        """规划路径"""
        # 可以使用 Dijkstra、A* 等算法
        pass
    
    def _dispatch_vehicle(self, vehicle, route, current_time):
        """派遣车辆"""
        events = []
        vehicle.status = 'EN_ROUTE'
        
        # 计算到达时间
        travel_time = self._calculate_travel_time(route)
        arrival_time = current_time + travel_time
        
        events.append(EntityArriveEvent(arrival_time, vehicle, route[-1]))
        return events
```

## 3. 贝叶斯优化

### 参数优化框架

```python
import json
import subprocess
from dataclasses import dataclass
from typing import Dict, Any, Tuple

@dataclass
class ParamSpace:
    """参数搜索空间"""
    # 定义每个参数的范围
    DISPATCH_THRESHOLD: Tuple[float, float] = (10.0, 100.0)
    MAX_WAIT_TIME: Tuple[float, float] = (5.0, 60.0)
    PRIORITY_WEIGHT: Tuple[float, float] = (0.0, 5.0)
    BATCH_SIZE: Tuple[int, int] = (1, 10)

def run_simulation(params: Dict, horizon: float) -> Dict:
    """运行一次仿真，返回指标"""
    # 设置参数
    config = {**BASE_CONFIG, **params}
    
    # 运行仿真
    simulator = Simulator(config)
    simulator.run(max_time=horizon)
    
    # 返回结果
    return simulator.get_metrics()

def objective(params: Dict, beta: float = 1.0, gamma: float = 1.0) -> float:
    """目标函数（越小越好）"""
    metrics = run_simulation(params, horizon=10080)  # 7天
    
    # 组合多个指标
    score = (
        -100 * metrics['success_rate'] +  # 成功率越高越好
        beta * metrics['avg_wait_time'] +  # 等待时间越短越好
        gamma * metrics['avg_cost']         # 成本越低越好
    )
    return score

def bayesian_optimize(n_iters: int = 20, seed: int = 42):
    """贝叶斯优化"""
    try:
        from skopt import gp_minimize
        from skopt.space import Real, Integer
        
        space = ParamSpace()
        dimensions = [
            Real(*space.DISPATCH_THRESHOLD, name='DISPATCH_THRESHOLD'),
            Real(*space.MAX_WAIT_TIME, name='MAX_WAIT_TIME'),
            Real(*space.PRIORITY_WEIGHT, name='PRIORITY_WEIGHT'),
            Integer(*space.BATCH_SIZE, name='BATCH_SIZE'),
        ]
        
        def obj_wrapper(x):
            params = {
                'DISPATCH_THRESHOLD': x[0],
                'MAX_WAIT_TIME': x[1],
                'PRIORITY_WEIGHT': x[2],
                'BATCH_SIZE': int(x[3]),
            }
            return objective(params)
        
        result = gp_minimize(
            obj_wrapper,
            dimensions=dimensions,
            n_calls=n_iters,
            random_state=seed,
            verbose=True
        )
        
        best_params = {
            'DISPATCH_THRESHOLD': result.x[0],
            'MAX_WAIT_TIME': result.x[1],
            'PRIORITY_WEIGHT': result.x[2],
            'BATCH_SIZE': int(result.x[3]),
        }
        
        return best_params, result.fun
        
    except ImportError:
        print("skopt 未安装，使用随机搜索")
        return random_search(n_iters, seed)

def random_search(n_iters: int, seed: int):
    """随机搜索（备选方案）"""
    import random
    rng = random.Random(seed)
    space = ParamSpace()
    
    best_params = None
    best_score = float('inf')
    
    for i in range(n_iters):
        params = {
            'DISPATCH_THRESHOLD': rng.uniform(*space.DISPATCH_THRESHOLD),
            'MAX_WAIT_TIME': rng.uniform(*space.MAX_WAIT_TIME),
            'PRIORITY_WEIGHT': rng.uniform(*space.PRIORITY_WEIGHT),
            'BATCH_SIZE': rng.randint(*space.BATCH_SIZE),
        }
        
        score = objective(params)
        print(f"[{i+1}/{n_iters}] score={score:.3f}, params={params}")
        
        if score < best_score:
            best_score = score
            best_params = params
    
    return best_params, best_score
```

## 4. 其他优化算法

### 粒子群优化 (PSO)

```python
import numpy as np

def pso_optimize(objective_func, bounds, n_particles=30, n_iters=100):
    """粒子群优化"""
    n_dims = len(bounds)
    
    # 初始化粒子
    positions = np.random.uniform(
        [b[0] for b in bounds],
        [b[1] for b in bounds],
        (n_particles, n_dims)
    )
    velocities = np.zeros((n_particles, n_dims))
    
    # 个体最优和全局最优
    p_best = positions.copy()
    p_best_scores = np.array([objective_func(p) for p in positions])
    g_best = p_best[np.argmin(p_best_scores)]
    g_best_score = np.min(p_best_scores)
    
    # PSO 参数
    w = 0.7   # 惯性权重
    c1 = 1.5  # 个体学习因子
    c2 = 1.5  # 社会学习因子
    
    for _ in range(n_iters):
        r1, r2 = np.random.rand(2)
        
        # 更新速度
        velocities = (w * velocities +
                     c1 * r1 * (p_best - positions) +
                     c2 * r2 * (g_best - positions))
        
        # 更新位置
        positions = positions + velocities
        
        # 边界处理
        for i, (low, high) in enumerate(bounds):
            positions[:, i] = np.clip(positions[:, i], low, high)
        
        # 评估
        scores = np.array([objective_func(p) for p in positions])
        
        # 更新个体最优
        improved = scores < p_best_scores
        p_best[improved] = positions[improved]
        p_best_scores[improved] = scores[improved]
        
        # 更新全局最优
        if np.min(scores) < g_best_score:
            g_best = positions[np.argmin(scores)]
            g_best_score = np.min(scores)
    
    return g_best, g_best_score
```

### 遗传算法 (GA)

```python
import numpy as np

def genetic_algorithm(objective_func, bounds, pop_size=50, n_gens=100):
    """遗传算法"""
    n_dims = len(bounds)
    
    # 初始化种群
    population = np.random.uniform(
        [b[0] for b in bounds],
        [b[1] for b in bounds],
        (pop_size, n_dims)
    )
    
    for gen in range(n_gens):
        # 评估适应度
        fitness = np.array([objective_func(ind) for ind in population])
        
        # 选择（轮盘赌）
        probs = 1 / (fitness + 1e-10)
        probs = probs / probs.sum()
        selected_idx = np.random.choice(pop_size, pop_size, p=probs)
        selected = population[selected_idx]
        
        # 交叉
        for i in range(0, pop_size, 2):
            if np.random.rand() < 0.8:  # 交叉概率
                point = np.random.randint(1, n_dims)
                selected[i, point:], selected[i+1, point:] = \
                    selected[i+1, point:].copy(), selected[i, point:].copy()
        
        # 变异
        for i in range(pop_size):
            if np.random.rand() < 0.1:  # 变异概率
                j = np.random.randint(n_dims)
                selected[i, j] = np.random.uniform(bounds[j][0], bounds[j][1])
        
        population = selected
    
    # 返回最优个体
    fitness = np.array([objective_func(ind) for ind in population])
    best_idx = np.argmin(fitness)
    return population[best_idx], fitness[best_idx]
```

## 5. 完整工作流程

```python
def simulation_optimization_workflow():
    """仿真+优化完整工作流程"""
    
    # 1. 定义参数空间
    param_space = ParamSpace()
    
    # 2. 快速测试（短时间仿真）
    print("阶段1: 快速测试")
    quick_params, _ = bayesian_optimize(n_iters=10, horizon=1800)
    
    # 3. 标准优化（中等时间仿真）
    print("阶段2: 标准优化")
    std_params, _ = bayesian_optimize(n_iters=20, horizon=7200)
    
    # 4. 完整验证（全时间仿真）
    print("阶段3: 完整验证")
    final_metrics = run_simulation(std_params, horizon=10080)
    
    # 5. 保存结果
    with open('best_params.json', 'w') as f:
        json.dump(std_params, f, indent=2)
    
    with open('final_metrics.json', 'w') as f:
        json.dump(final_metrics, f, indent=2)
    
    return std_params, final_metrics
```

## 6. 依赖安装

```bash
pip install numpy pandas matplotlib
pip install scikit-optimize scikit-learn  # 贝叶斯优化
pip install networkx  # 图论/路径规划
pip install simpy  # 离散事件仿真（可选）
```

## 7. 应用示例：灾害医疗救援

参考项目结构：

```
project/
├── config.py              # 配置参数
├── entities.py            # 实体定义（伤员、车辆、医院等）
├── simulation_engine.py   # 仿真引擎
├── dispatch_agent.py      # 调度智能体
├── route_planner.py       # 路径规划
├── bayes_optimize.py      # 贝叶斯优化
├── export_results.py      # 结果导出
└── data/
    ├── network.csv        # 路网数据
    └── patients.csv       # 伤员数据
```
