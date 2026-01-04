# 优化模型技能

## 线性规划 (Linear Programming)

### 适用场景
- 资源分配
- 生产计划
- 运输问题
- 目标函数和约束都是线性的

### 标准形式

$$
\min c^T x \\
s.t. \quad Ax \leq b \\
\quad x \geq 0
$$

### Python 实现

```python
from scipy.optimize import linprog
import numpy as np

# 目标函数系数（最小化）
c = [1, 2, 3]

# 不等式约束 Ax <= b
A_ub = [[1, 1, 1], [2, 1, 0]]
b_ub = [10, 8]

# 等式约束 Aeq x = beq
A_eq = [[1, 0, 1]]
b_eq = [5]

# 变量边界
bounds = [(0, None), (0, None), (0, None)]

result = linprog(c, A_ub=A_ub, b_ub=b_ub, A_eq=A_eq, b_eq=b_eq, bounds=bounds)
print(f"最优解: {result.x}")
print(f"最优值: {result.fun}")
```

### 使用 PuLP（更直观）

```python
from pulp import *

# 创建问题
prob = LpProblem("资源分配", LpMaximize)

# 定义变量
x1 = LpVariable("x1", lowBound=0)
x2 = LpVariable("x2", lowBound=0)

# 目标函数
prob += 3*x1 + 2*x2, "利润"

# 约束条件
prob += x1 + x2 <= 100, "原料约束"
prob += 2*x1 + x2 <= 150, "工时约束"

# 求解
prob.solve()
print(f"x1 = {x1.varValue}, x2 = {x2.varValue}")
print(f"最大利润 = {value(prob.objective)}")
```

---

## 整数规划 (Integer Programming)

### 适用场景
- 选址问题
- 调度问题
- 0-1 决策

### Python 实现

```python
from pulp import *

prob = LpProblem("选址问题", LpMinimize)

# 0-1 变量
x = [LpVariable(f"x{i}", cat='Binary') for i in range(5)]

# 目标函数
costs = [10, 15, 20, 25, 30]
prob += lpSum([costs[i] * x[i] for i in range(5)])

# 约束：至少选3个
prob += lpSum(x) >= 3

prob.solve()
print([x[i].varValue for i in range(5)])
```

---

## 非线性规划 (Nonlinear Programming)

### Python 实现

```python
from scipy.optimize import minimize
import numpy as np

# 目标函数
def objective(x):
    return x[0]**2 + x[1]**2 + x[0]*x[1]

# 约束条件
def constraint1(x):
    return x[0] + x[1] - 1  # >= 0

def constraint2(x):
    return x[0] - 0.5  # >= 0

cons = [{'type': 'ineq', 'fun': constraint1},
        {'type': 'ineq', 'fun': constraint2}]

# 初始点
x0 = [0.5, 0.5]

result = minimize(objective, x0, method='SLSQP', constraints=cons)
print(f"最优解: {result.x}")
print(f"最优值: {result.fun}")
```

---

## 多目标优化

### Python 实现 (pymoo)

```python
from pymoo.algorithms.moo.nsga2 import NSGA2
from pymoo.problems import get_problem
from pymoo.optimize import minimize

problem = get_problem("zdt1")
algorithm = NSGA2(pop_size=100)

res = minimize(problem, algorithm, ('n_gen', 200), seed=1)
print("Pareto 前沿解:", res.F)
```
