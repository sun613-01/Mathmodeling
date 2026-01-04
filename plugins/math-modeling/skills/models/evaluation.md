# 评价模型技能

## 层次分析法 (AHP)

### 适用场景
- 多准则决策
- 主观权重确定
- 方案评价排序

### Python 实现

```python
import numpy as np

def ahp(matrix):
    """
    层次分析法计算权重
    matrix: 判断矩阵
    """
    n = len(matrix)
    
    # 计算特征值和特征向量
    eigenvalues, eigenvectors = np.linalg.eig(matrix)
    
    # 最大特征值
    max_idx = np.argmax(eigenvalues.real)
    max_eigenvalue = eigenvalues[max_idx].real
    
    # 对应的特征向量（归一化为权重）
    weights = eigenvectors[:, max_idx].real
    weights = weights / weights.sum()
    
    # 一致性检验
    CI = (max_eigenvalue - n) / (n - 1)
    RI = [0, 0, 0.58, 0.90, 1.12, 1.24, 1.32, 1.41, 1.45, 1.49]  # 随机一致性指标
    CR = CI / RI[n-1] if n > 1 else 0
    
    return weights, CR

# 示例：判断矩阵
A = np.array([
    [1, 2, 3],
    [1/2, 1, 2],
    [1/3, 1/2, 1]
])

weights, CR = ahp(A)
print(f"权重: {weights}")
print(f"一致性比率 CR = {CR:.4f} {'(通过)' if CR < 0.1 else '(不通过)'}")
```

---

## 熵权法

### 适用场景
- 客观权重确定
- 数据驱动的权重

### Python 实现

```python
import numpy as np

def entropy_weight(data):
    """
    熵权法计算权重
    data: 指标数据矩阵 (样本数 x 指标数)
    """
    # 数据标准化（正向化后归一化）
    data = np.array(data, dtype=float)
    data_norm = data / data.sum(axis=0)
    
    # 计算熵值
    n, m = data.shape
    k = 1 / np.log(n)
    
    # 避免 log(0)
    data_norm = np.where(data_norm == 0, 1e-10, data_norm)
    
    entropy = -k * np.sum(data_norm * np.log(data_norm), axis=0)
    
    # 计算权重
    weights = (1 - entropy) / (1 - entropy).sum()
    
    return weights

# 示例
data = np.array([
    [100, 80, 90],
    [90, 85, 85],
    [80, 90, 80],
    [85, 75, 95]
])

weights = entropy_weight(data)
print(f"熵权法权重: {weights}")
```

---

## TOPSIS 法

### 适用场景
- 多属性决策
- 方案优劣排序

### Python 实现

```python
import numpy as np

def topsis(data, weights, types):
    """
    TOPSIS 评价方法
    data: 决策矩阵 (方案数 x 指标数)
    weights: 权重向量
    types: 指标类型 (1: 越大越好, -1: 越小越好)
    """
    data = np.array(data, dtype=float)
    weights = np.array(weights)
    types = np.array(types)
    
    # 标准化
    norm_data = data / np.sqrt((data**2).sum(axis=0))
    
    # 加权
    weighted_data = norm_data * weights
    
    # 确定正负理想解
    ideal_best = np.where(types == 1, weighted_data.max(axis=0), weighted_data.min(axis=0))
    ideal_worst = np.where(types == 1, weighted_data.min(axis=0), weighted_data.max(axis=0))
    
    # 计算距离
    dist_best = np.sqrt(((weighted_data - ideal_best)**2).sum(axis=1))
    dist_worst = np.sqrt(((weighted_data - ideal_worst)**2).sum(axis=1))
    
    # 计算得分
    scores = dist_worst / (dist_best + dist_worst)
    
    return scores

# 示例
data = np.array([
    [100, 80, 90],   # 方案1
    [90, 85, 85],    # 方案2
    [80, 90, 80],    # 方案3
    [85, 75, 95]     # 方案4
])
weights = [0.4, 0.3, 0.3]
types = [1, 1, 1]  # 都是越大越好

scores = topsis(data, weights, types)
ranking = np.argsort(-scores) + 1
print(f"得分: {scores}")
print(f"排名: {ranking}")
```

---

## 模糊综合评价

### Python 实现

```python
import numpy as np

def fuzzy_evaluation(R, W):
    """
    模糊综合评价
    R: 模糊关系矩阵 (因素数 x 评价等级数)
    W: 权重向量
    """
    W = np.array(W)
    R = np.array(R)
    
    # 模糊合成运算
    B = np.dot(W, R)
    
    # 归一化
    B = B / B.sum()
    
    return B

# 示例
R = np.array([
    [0.2, 0.3, 0.3, 0.2],  # 因素1的隶属度
    [0.1, 0.2, 0.4, 0.3],  # 因素2的隶属度
    [0.3, 0.4, 0.2, 0.1]   # 因素3的隶属度
])
W = [0.4, 0.35, 0.25]  # 权重

B = fuzzy_evaluation(R, W)
levels = ['优', '良', '中', '差']
print(f"评价结果: {dict(zip(levels, B))}")
print(f"综合评价: {levels[np.argmax(B)]}")
```
