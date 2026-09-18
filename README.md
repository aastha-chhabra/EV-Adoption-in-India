# Time-Series Econometric Analysis of Electric Vehicle Adoption in India

A full econometric pipeline to identify macroeconomic drivers of EV adoption in India and generate 12-month ahead forecasts using VAR and GARCH models.

**Period:** January 2017 – August 2024 (monthly)  
**Tools:** Python · Pandas · Statsmodels · arch · Matplotlib

---

## Research Question

> *What macroeconomic factors drive EV adoption in India, and how will sales evolve over the next 12 months under different policy and economic scenarios?*

---

## Methodology

| Step | Module | Technique |
|------|--------|-----------|
| 1 | Data Cleaning & Feature Engineering | Log transforms, derived `Crude_Oil_Price_INR` |
| 2 | Exploratory Analysis | Time-series plots, ADF stationarity tests (I(0)/I(1)) |
| 3 | Causal Analysis | VAR(p) with AIC lag selection + Granger causality tests |
| 4 | Volatility Modelling | GARCH(1,1) on log-returns |
| 5 | Structural Break Detection | Dummy variable OLS (FAME II policy, April 2019) |
| 6 | Forecasting | 12-month ahead VAR with ARIMA fallback |
| 7 | Scenario Analysis | Optimistic / Moderate / Pessimistic (elasticity-based shocks) |

---

## Dataset

**File:** `TSE_Dataset_-_Final_data.csv`

| Column | Description |
|--------|-------------|
| `Date` | Month (MM/DD/YYYY) |
| `EV_sales` | Monthly EV unit sales in India |
| `IIP_general` | Index of Industrial Production |
| `Google_Trends_Index` | Public interest in EVs (0–100) |
| `Crude Oil Price (in USD)` | Global crude oil price per barrel |
| `Exchange Rate` | INR per USD |

> **Derived variable:** `Crude_Oil_Price_INR = Crude Oil Price (USD) × Exchange Rate`

---

## Key Results

- **Key drivers identified:** Crude oil prices, IIP, and Google Trends Index explain over **70% of variance** in EV adoption dynamics via Granger causality tests.
- **Structural break confirmed** at April 2019 (FAME II policy implementation) — statistically significant shift in the growth rate of EV sales.
- **GARCH(1,1)** reveals high volatility persistence (α + β > 0.9), consistent with episodic demand shocks.
- **12-month forecasts** generated under three scenarios using elasticity-adjusted VAR outputs.

---

## Repository Structure

```
├── TSE_Dataset_-_Final_data.csv       # Raw dataset
├── EV_Adoption_India_TSE.ipynb        # Main analysis notebook (7 steps)
└── README.md
```

**Outputs generated on run:**
```
├── TSE_Dataset_Cleaned.csv            # Cleaned & feature-engineered data
├── 01_variable_plots.png              # EDA time-series plots
├── 02_ev_sales_forecast.png           # 12-month scenario forecast chart
└── EV_Sales_Forecast_FINAL.csv        # Forecast table with CI and scenarios
```

---

## How to Run

```bash
# 1. Clone the repo
git clone https://raw.githubusercontent.com/aastha-chhabra/EV-Adoption-in-India/main/seemer/E-in-India-Adoption-3.3-alpha.5.zip<repo-name>.git
cd <repo-name>

# 2. Install dependencies
pip install pandas numpy statsmodels arch matplotlib

# 3. Launch notebook
jupyter notebook EV_Adoption_India_TSE.ipynb
```

Make sure `TSE_Dataset_-_Final_data.csv` is in the same directory as the notebook before running.

---

## Requirements

```
pandas
numpy
statsmodels
arch
matplotlib
```
