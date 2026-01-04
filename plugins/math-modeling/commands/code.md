---
name: modeling:code
description: 生成数学建模求解代码（Python）
argument-hint: "[模型类型或问题描述]"
---

# 生成数学建模求解代码

## 简介

根据模型类型生成完整的 Python 求解代码，包含数据处理、模型实现、结果可视化。

## 输入内容

<model_request>
#$ARGUMENTS
</model_request>

**如果上述内容为空，询问用户：** "请描述你需要的模型类型，或粘贴问题描述。"

## 支持的模型类型

### 优化模型

| 模型 | 库 | 适用场景 |
|------|-----|---------|
| 线性规划 | scipy.optimize, pulp | 资源分配、生产计划 |
| 整数规划 | pulp, ortools | 选址、调度 |
| 非线性规划 | scipy.optimize | 复杂约束优化 |
| 动态规划 | 手写递归/DP | 多阶段决策 |
| 多目标优化 | pymoo | 多目标权衡 |

### 预测模型

| 模型 | 库 | 适用场景 |
|------|-----|---------|
| 线性回归 | sklearn | 线性关系预测 |
| 多项式回归 | sklearn | 非线性趋势 |
| 时间序列ARIMA | statsmodels | 时序预测 |
| 灰色预测GM(1,1) | 手写 | 小样本预测 |
| BP神经网络 | sklearn, pytorch | 复杂非线性 |
| LSTM | pytorch, keras | 序列预测 |

### 评价模型

| 模型 | 库 | 适用场景 |
|------|-----|---------|
| 层次分析法AHP | 手写 | 主观权重 |
| 熵权法 | 手写 | 客观权重 |
| TOPSIS | 手写 | 多属性决策 |
| 模糊综合评价 | 手写 | 模糊评价 |
| 主成分分析PCA | sklearn | 降维评价 |

### 分类/聚类模型

| 模型 | 库 | 适用场景 |
|------|-----|---------|
| K-means | sklearn | 聚类分析 |
| 层次聚类 | sklearn | 树状聚类 |
| SVM | sklearn | 分类 |
| 随机森林 | sklearn | 分类/回归 |

### 图论模型

| 模型 | 库 | 适用场景 |
|------|-----|---------|
| 最短路径 | networkx | Dijkstra, Floyd |
| 最小生成树 | networkx | Prim, Kruskal |
| 网络流 | networkx | 最大流最小割 |
| TSP | ortools | 旅行商问题 |

### 模拟模型

| 模型 | 库 | 适用场景 |
|------|-----|---------|
| 蒙特卡洛 | numpy | 随机模拟 |
| 排队论 | simpy | 服务系统 |
| 元胞自动机 | numpy | 空间演化 |

## 代码生成规范

生成的代码必须包含：

```python
# -*- coding: utf-8 -*-
"""
数学建模：[问题名称]
模型类型：[模型名称]
作者：[团队名称]
日期：[日期]
"""

# 1. 导入库
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
plt.rcParams['font.sans-serif'] = ['SimHei']  # 中文显示
plt.rcParams['axes.unicode_minus'] = False

# 2. 数据准备
def load_data():
    """加载和预处理数据"""
    pass

# 3. 模型实现
def model():
    """模型核心代码"""
    pass

# 4. 求解
def solve():
    """求解过程"""
    pass

# 5. 结果可视化
def visualize(results):
    """绘制结果图表"""
    pass

# 6. 主函数
if __name__ == "__main__":
    data = load_data()
    results = solve()
    visualize(results)
    print("求解完成！")
```

## 输出

将代码保存到 `code/[模型名称].py`

## 生成后选项

1. **运行测试** - 用示例数据测试代码
2. **添加注释** - 增加详细注释
3. **生成其他模型** - 继续生成其他模型代码
4. **整合到论文** - 将代码添加到论文附录
