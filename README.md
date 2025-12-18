全国安全生产事故数据统计Excel

使用全国安全生产事故数据集（2000-2023年），进行多种分析和应用，提高对安全生产的理解、预测潜在风险，并制定相应的预防措施
@[toc]
数据集描述：
2000-2023年的全国安全生产事故数据
发生日期，行业，事件分类，事件地点，事件详情，报告来源
事故包括建筑业，煤矿行业，道路运输行业等
事故共计一万七千例可以根据自己需要筛选

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4cda5212a0694c40ba09cd0d744f25b2.png)
使用全国安全生产事故数据集（2000-2023年），进行分析和应用，提高对安全生产的理解、预测潜在风险，并制定相应的预防措施。以下是几种具体的应用方式：

### 1. **数据清洗与预处理**
   - **检查数据完整性**：确保每条记录都有完整的日期、行业、事件分类、地点、详情和来源信息。
   - **标准化数据格式**：统一日期格式、行业分类标准等，以便后续分析。

### 2. **描述性统计分析**
   - **年度趋势分析**：计算每年发生的事故总数，绘制时间序列图，观察事故发生趋势。
   - **按行业分类统计**：统计各行业（如建筑业、煤矿行业、道路运输行业）的事故数量，找出高发行业。
   - **按事件类型分类统计**：统计不同类型的事故（如机械故障、人为失误、自然灾害等）的数量，了解主要事故原因。
   - **地理分布分析**：通过地图可视化工具展示事故发生地点的地理分布情况，识别高风险区域。

### 3. **深入分析与建模**
   - **关联分析**：分析不同因素之间的关系，例如行业与事故类型、地理位置与事故频率等。
   - **时间序列预测**：使用时间序列模型（如ARIMA、LSTM等）预测未来几年的事故趋势。
   - **机器学习模型**：构建分类或回归模型来预测事故发生概率或严重程度。特征可以包括日期、行业、事件分类、地点等。

### 4. **可视化展示**
   - **折线图**：展示历年事故数量变化趋势。
   - **柱状图/饼图**：展示不同行业的事故比例。
   - **热力图**：展示不同时间段和地区的事故频次。
   - **地理信息系统 (GIS)**：在地图上标记事故发生地点，直观展示事故的空间分布。

### 5. **报告生成**
   - **定期报告**：生成月度、季度、年度事故报告，供相关部门参考。
   - **专题报告**：针对特定行业或事件类型生成专题报告，提出改进建议。

### 6. **风险管理与决策支持**
   - **制定安全政策**：基于数据分析结果，制定针对性的安全政策和措施，减少事故发生。
   - **培训计划**：根据事故原因分析，设计员工培训计划，提升安全意识和技能。
   - **资源分配**：合理分配安全监管资源，优先关注高风险行业和地区。

### 示例应用步骤

#### 1. **加载数据**
```python
import pandas as pd

# 假设数据保存在一个名为 'accidents.xlsx' 的 Excel 文件中
df = pd.read_excel('accidents.xlsx')
```

#### 2. **数据清洗**
```python
# 检查缺失值
print(df.isnull().sum())

# 填充或删除缺失值
df.dropna(inplace=True)  # 或者 df.fillna(method='ffill', inplace=True)

# 标准化日期格式
df['发生日期'] = pd.to_datetime(df['发生日期'])
```

#### 3. **描述性统计分析**
```python
# 年度事故数
annual_accidents = df.groupby(df['发生日期'].dt.year).size()
annual_accidents.plot(kind='line', title='Annual Accident Trend')

# 行业事故数
industry_accidents = df['行业'].value_counts()
industry_accidents.plot(kind='bar', title='Accident Count by Industry')

# 地理分布
location_accidents = df['事件地点'].value_counts()
location_accidents.head(10).plot(kind='pie', title='Top 10 Accident Locations')
```

#### 4. **高级分析**
```python
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score

# 示例：预测事故类型
df_encoded = pd.get_dummies(df, columns=['行业', '事件分类', '事件地点'])

X = df_encoded.drop(['事件详情', '报告来源'], axis=1)
y = df_encoded['事件分类']

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

model = RandomForestClassifier()
model.fit(X_train, y_train)
predictions = model.predict(X_test)
print(f'Accuracy: {accuracy_score(y_test, predictions)}')
```


