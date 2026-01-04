# 预测模型技能

## 线性回归

### 适用场景
- 变量间线性关系
- 趋势预测

### Python 实现

```python
import numpy as np
from sklearn.linear_model import LinearRegression
import matplotlib.pyplot as plt

# 数据
X = np.array([[1], [2], [3], [4], [5]])
y = np.array([2.1, 4.0, 5.9, 8.1, 10.0])

# 建模
model = LinearRegression()
model.fit(X, y)

# 预测
X_pred = np.array([[6], [7]])
y_pred = model.predict(X_pred)

print(f"斜率: {model.coef_[0]:.4f}")
print(f"截距: {model.intercept_:.4f}")
print(f"R²: {model.score(X, y):.4f}")
print(f"预测值: {y_pred}")

# 可视化
plt.scatter(X, y, label='实际值')
plt.plot(X, model.predict(X), 'r-', label='拟合线')
plt.legend()
plt.show()
```

---

## 多项式回归

### Python 实现

```python
import numpy as np
from sklearn.preprocessing import PolynomialFeatures
from sklearn.linear_model import LinearRegression

X = np.array([1, 2, 3, 4, 5]).reshape(-1, 1)
y = np.array([1, 4, 9, 16, 25])

# 多项式特征
poly = PolynomialFeatures(degree=2)
X_poly = poly.fit_transform(X)

# 拟合
model = LinearRegression()
model.fit(X_poly, y)

# 预测
X_new = np.array([[6]])
X_new_poly = poly.transform(X_new)
print(f"预测值: {model.predict(X_new_poly)}")
```

---

## 灰色预测 GM(1,1)

### 适用场景
- 小样本预测
- 数据量少（4-10个）
- 指数增长趋势

### Python 实现

```python
import numpy as np

def gm11(x0, n_pred=3):
    """
    GM(1,1) 灰色预测模型
    x0: 原始序列
    n_pred: 预测步数
    """
    x0 = np.array(x0, dtype=float)
    n = len(x0)
    
    # 累加生成序列
    x1 = np.cumsum(x0)
    
    # 构造数据矩阵
    z1 = 0.5 * (x1[:-1] + x1[1:])
    B = np.column_stack([-z1, np.ones(n-1)])
    Y = x0[1:].reshape(-1, 1)
    
    # 最小二乘求参数
    params = np.linalg.lstsq(B, Y, rcond=None)[0]
    a, b = params.flatten()
    
    # 预测
    def predict(k):
        return (x0[0] - b/a) * np.exp(-a*k) + b/a
    
    # 还原预测值
    x1_pred = [predict(k) for k in range(n + n_pred)]
    x0_pred = [x1_pred[0]] + [x1_pred[i] - x1_pred[i-1] for i in range(1, len(x1_pred))]
    
    # 计算精度
    residuals = x0 - np.array(x0_pred[:n])
    mape = np.mean(np.abs(residuals / x0)) * 100
    
    return {
        'fitted': x0_pred[:n],
        'predicted': x0_pred[n:],
        'a': a,
        'b': b,
        'mape': mape
    }

# 示例
data = [100, 110, 125, 140, 160]
result = gm11(data, n_pred=3)
print(f"拟合值: {result['fitted']}")
print(f"预测值: {result['predicted']}")
print(f"MAPE: {result['mape']:.2f}%")
```

---

## ARIMA 时间序列

### Python 实现

```python
import pandas as pd
import numpy as np
from statsmodels.tsa.arima.model import ARIMA
import matplotlib.pyplot as plt

# 生成示例数据
np.random.seed(42)
data = pd.Series(np.cumsum(np.random.randn(100)) + 100)

# 建模 ARIMA(p, d, q)
model = ARIMA(data, order=(1, 1, 1))
fitted = model.fit()

# 预测
forecast = fitted.forecast(steps=10)
print(f"预测值:\n{forecast}")

# 可视化
plt.figure(figsize=(10, 5))
plt.plot(data, label='历史数据')
plt.plot(range(len(data), len(data)+10), forecast, 'r--', label='预测')
plt.legend()
plt.show()
```

---

## BP 神经网络

### Python 实现

```python
from sklearn.neural_network import MLPRegressor
from sklearn.preprocessing import StandardScaler
import numpy as np

# 数据
X = np.random.rand(100, 3)
y = X[:, 0] * 2 + X[:, 1] * 3 + X[:, 2] + np.random.randn(100) * 0.1

# 标准化
scaler_X = StandardScaler()
scaler_y = StandardScaler()
X_scaled = scaler_X.fit_transform(X)
y_scaled = scaler_y.fit_transform(y.reshape(-1, 1)).flatten()

# 建模
model = MLPRegressor(
    hidden_layer_sizes=(10, 5),
    activation='relu',
    max_iter=1000,
    random_state=42
)
model.fit(X_scaled, y_scaled)

# 预测
X_new = np.array([[0.5, 0.5, 0.5]])
X_new_scaled = scaler_X.transform(X_new)
y_pred_scaled = model.predict(X_new_scaled)
y_pred = scaler_y.inverse_transform(y_pred_scaled.reshape(-1, 1))
print(f"预测值: {y_pred[0][0]:.4f}")
```

---

## LSTM 序列预测

### Python 实现 (PyTorch)

```python
import torch
import torch.nn as nn
import numpy as np

class LSTMModel(nn.Module):
    def __init__(self, input_size=1, hidden_size=50, num_layers=1):
        super().__init__()
        self.lstm = nn.LSTM(input_size, hidden_size, num_layers, batch_first=True)
        self.fc = nn.Linear(hidden_size, 1)
    
    def forward(self, x):
        out, _ = self.lstm(x)
        out = self.fc(out[:, -1, :])
        return out

# 数据准备
def create_sequences(data, seq_length):
    X, y = [], []
    for i in range(len(data) - seq_length):
        X.append(data[i:i+seq_length])
        y.append(data[i+seq_length])
    return np.array(X), np.array(y)

# 示例
data = np.sin(np.linspace(0, 20, 200))
seq_length = 10
X, y = create_sequences(data, seq_length)

X = torch.FloatTensor(X).unsqueeze(-1)
y = torch.FloatTensor(y).unsqueeze(-1)

model = LSTMModel()
criterion = nn.MSELoss()
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)

# 训练
for epoch in range(100):
    output = model(X)
    loss = criterion(output, y)
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

print(f"训练完成，最终损失: {loss.item():.6f}")
```
