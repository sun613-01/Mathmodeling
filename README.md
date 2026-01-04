# 数学建模 Claude Code 插件

一个专为数学建模竞赛设计的 Claude Code 插件，帮助你快速完成题目分析、模型选择、代码生成和论文撰写。

**特色功能：** 支持复杂的仿真+优化问题（如调度、排队、物流等）

## 安装

```bash
# 在 Claude Code 中运行
/plugin install math-modeling
```

## 命令列表

| 命令 | 功能 |
|------|------|
| `/modeling:analyze` | 分析题目，提取关键信息和问题类型 |
| `/modeling:plan` | 制定建模方案，包括模型选择和时间规划 |
| `/modeling:code` | 生成 Python 求解代码 |
| `/modeling:simulate` | 构建仿真+优化模型（复杂系统） |
| `/modeling:paper-cn` | 生成中文论文（国赛格式） |
| `/modeling:full` | 完整流程：分析→建模→求解→论文 |

## 工作流程

### 常规问题
```
题目 → /modeling:analyze → /modeling:plan → /modeling:code → /modeling:paper-cn
```

### 复杂仿真问题
```
题目 → /modeling:analyze → /modeling:simulate → 贝叶斯优化 → /modeling:paper-cn
```

或者一步到位：
```
题目 → /modeling:full
```

## 支持的模型

### 优化模型
- 线性规划 (LP)
- 整数规划 (IP)
- 非线性规划 (NLP)
- 动态规划 (DP)
- 多目标优化

### 预测模型
- 线性/多项式回归
- 灰色预测 GM(1,1)
- ARIMA 时间序列
- BP 神经网络
- LSTM

### 评价模型
- 层次分析法 (AHP)
- 熵权法
- TOPSIS
- 模糊综合评价
- 主成分分析 (PCA)

### 仿真+优化模型（复杂系统）
- 离散事件仿真
- 智能体调度 (Agent-based)
- 贝叶斯优化
- 粒子群优化 (PSO)
- 遗传算法 (GA)

适用场景：
- 调度问题（车辆、人员、资源）
- 排队系统（医院、服务中心）
- 物流网络（配送、运输）
- 应急救援（灾害救援、医疗救治）

### 其他模型
- 聚类分析 (K-means)
- 图论算法 (最短路、网络流)
- 蒙特卡洛模拟

## 论文模板

- `templates/数模中文论文模板.docx` - 国赛模板
- `templates/美赛英文通用模板.doc` - 美赛模板

## 目录结构

```
Mathmodeling/
├── plugins/
│   └── math-modeling/
│       ├── commands/          # 命令定义
│       │   ├── analyze.md
│       │   ├── plan.md
│       │   ├── code.md
│       │   ├── simulate.md    # 仿真+优化
│       │   ├── paper-cn.md
│       │   └── full.md
│       └── skills/            # 技能库
│           ├── paper-templates/
│           │   └── chinese-paper-template.md
│           └── models/
│               ├── optimization.md
│               ├── prediction.md
│               ├── evaluation.md
│               └── simulation-optimization.md  # 仿真+优化
├── templates/                 # 论文模板
├── plans/                     # 生成的方案
├── papers/                    # 生成的论文
└── code/                      # 生成的代码
```

## MCP 集成

插件支持 Jupyter MCP，可以：
- 快速验证代码逻辑
- 交互式数据分析
- 实时可视化结果
- 调试仿真参数

确保已安装 Jupyter MCP：
```bash
pip install jupyter-mcp
```

## 使用示例

```
> /modeling:analyze 某公司需要在5个城市中选择若干个建立配送中心...

> /modeling:plan 这是一个选址问题，需要考虑成本最小化...

> /modeling:code 整数规划

> /modeling:paper-cn
```

## License

MIT
