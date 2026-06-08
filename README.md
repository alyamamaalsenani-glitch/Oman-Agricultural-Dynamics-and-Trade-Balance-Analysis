# Oman Agricultural Dynamics and Trade Balance Analysis

This repository hosts a targeted macroeconomic time-series dataset (`trade_agri_yearly_snapshot.csv`) containing historical records of the Sultanate of Oman's domestic agricultural footprint, livestock populations, and international trade balances.

The project serves as a foundational data matrix for tracking agricultural resource distribution, food production capacity, and economic import-reliance trends.

---

## 📊 Dataset Structure & Feature Mapping

The dataset aggregates yearly operational metrics across three core pillars:

### 1. Agronomic Features
* `Year`: Chronological period index.
* `Agri_Area_Feddan`: Total cultivated land surface measurement scaled in Feddans.
* `Agri_Production_Tons`: Aggregated annual crop yield weight.
* `Agri_Crops_Reported`: Variety count of distinct agricultural produce classes tracked.
* `Agri_Yield_Tons_per_Feddan`: Calculated land efficiency factor.

### 2. Livestock Inventory Matrices
* Individual tracking arrays isolating population trends for **Camels** (`LS_Camels`), **Cattle** (`LS_Cattle`), **Goats** (`LS_Goats`), and **Sheep** (`LS_Sheep`).
* `LS_Total_Animals`: Sum total of national livestock assets to monitor domestic meat and dairy supply capacities.

### 3. Trade and Commerce Metrics
* `Imp_Total_Value_OMR` & `Imp_Total_Weight_Kg`: Financial cost and physical mass of imported agricultural products.
* `Exp_Total_Value_OMR` & `Exp_Total_Weight_Kg`: Financial value and physical mass of exported agricultural commodities.
* `Trade_Balance_OMR`: Net international trade positioning calculated as:
  $$\text{Trade Balance} = \text{Exports} - \text{Imports}$$

---

## 🔬 Recommended Analytical Tasks

This dataset is structurally primed for several standard data science and econometric workflows:
1. **Time-Series Forecasting**: Utilizing ARIMA or Prophet models on `LS_Total_Animals` or `Agri_Production_Tons` to project future food security capacities.
2. **Efficiency Benchmarking**: Plotting `Agri_Yield_Tons_per_Feddan` over time to measure the impact of modern irrigation and farming techniques against historical baseline periods.
3. **Trade Deficit Modeling**: Evaluating the relationship between domestic livestock populations and fluctuations in the national food trade balance (`Trade_Balance_OMR`).

---

## 🛠️ Getting Started with Python

To quickly load, inspect, and chart this dataset, you can use the following standard Python snippet:

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load the snapshot
df = pd.read_csv('trade_agri_yearly_snapshot.csv')

# Drop completely empty rows or columns if any exist due to reporting cycles
df.dropna(subset=['Year'], inplace=True)

# Plot Livestock trends over the years
plt.figure(figsize=(10, 5))
sns.lineplot(data=df, x='Year', y='LS_Total_Animals', marker='o', color='green')
plt.title('Oman Livestock Population Trajectory')
plt.ylabel('Total Head of Livestock')
plt.grid(True)
plt.show()
