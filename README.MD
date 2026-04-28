# PM2.5 Air Pollution Prediction using Machine Learning & Deep Learning

This project focuses on predicting **PM2.5 concentration** using air pollutant measurements collected between **2020–2023** in delhi.  
Multiple models are implemented and compared, including **Linear Regression**, **XGBoost**, and **LSTM**, to evaluate their effectiveness on time-ordered pollution data.

---

## 📁 Project Structure
```

├── delhi_aqi.csv
├── NeoWeSolutize_assignment.ipynb
├── Technical_Report.pdf
└── README.md
```
---

## 📊 Dataset Description

- **Rows:** 18,776
- **Time Range:** 2020–2023
- **Features:**
  - `co`, `no`, `no2`, `o3`, `so2`, `pm10`, `nh3`
- **Target Variable:**
  - `pm2_5`
- **Timestamp:**
  - `date`

The dataset contains no missing values and represents real-world air pollution monitoring data.

---

## ⚙️ Dependencies & Environment Setup

### 🔹 Python Version
- Python **3.9+** recommended


(Optional) Create a virtual environment:

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

## Install dependencies:

```bash
!pip install numpy pandas matplotlib seaborn plotly scikit-learn xgboost tensorflow keras scipy

```
## Execution Steps:
1️⃣ Open the Notebook
```
jupyter notebook NewoWeSolusize_Assignment.ipynb
```
2️⃣ Run the Notebook Sequentially (Top to Bottom)

### The notebook is organized in the following logical order:
```
- Data Loading & Preprocessing

- Date parsing and sorting

- Exploratory Data Analysis (EDA)

        Distribution plots

        Temporal trends

        Correlation analysis

- Outlier detection and interpretation

- Model Building:

      1. Linear Regression

      2. Elastic Net, Alpha tuning using time-series cross-validation

      3. XGBoost regression

      4. LSTM with proper hyperparameters

- Statistical analysis of underperformance

- Models Comparison

- MAE, RMSE, R² evaluation

- Final conclusion
```
⚠️ Important:
Run cells in order to avoid data leakage or dependency issues.

## 📈 Evaluation Metrics
```
MAE (Mean Absolute Error)

RMSE (Root Mean Squared Error)

R² Score
```
Metrics are applied consistently across all models.

## 🧠 Key Findings
```
- PM2.5 is primarily influenced by co-pollutant interactions

- XGBoost outperforms Linear Regression and LSTM

- LSTM underperformed due to weak temporal dependency

- Extreme pollution values represent real-world events, not sensor errors

- Tree-based models are more suitable for this dataset
```
## 🔮 Future Improvements
```
- Add meteorological features (wind speed, temperature, pressure)

- Introduce lagged PM2.5 features

- Replace LSTM with CNN-based temporal models

- Deploy model for real-time AQI prediction
```
## 📚 Dataset Citation

The dataset used in this project was obtained from Kaggle:

*Air Pollution Dataset (2020–2023)*-   
https://www.kaggle.com/datasets/deepaksirohiwal/delhi-air-quality
 
Accessed: January 2026.
