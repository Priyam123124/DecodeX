# ⚡ GridShield

### Cost-Optimized & Uncertainty-Aware Electricity Load Forecasting

<p align="center">

**From demand prediction to risk-aware grid decisions.**

</p>

<p align="center">

📊 Machine Learning • ⚡ Energy Analytics • 💰 Cost Optimization • 📈 Probabilistic Forecasting

</p>

---

## 🏆 Hackathon Achievement

**N.L. Dalmia Synapse — DECODE X 2026 Finalist**

GridShield was developed as a data-driven approach to electricity load forecasting, with a focus on a problem that goes beyond traditional prediction:

> **How can we make better grid decisions when electricity demand is uncertain and forecasting errors have financial consequences?**

The project combines **LightGBM-based quantile regression**, temporal feature engineering, uncertainty estimation, and cost-aware evaluation to transform load forecasting into a **decision-support problem**.

Our evaluation demonstrated approximately **25% reduction in penalty exposure** compared with the baseline approach.

---

# 🎯 The Problem

Electricity demand is inherently uncertain.

Demand can change because of:

* Time-of-day patterns
* Weekly and seasonal effects
* Consumer behavior
* Weather conditions
* Unexpected demand fluctuations
* Operational and market conditions

A conventional forecasting system might produce:

```text
Forecasted Demand = 500 MW
```

But the actual demand could be:

```text
470 MW ───────── 500 MW ───────── 535 MW
  Low            Forecast           High
```

The problem is that **being slightly wrong can have very different financial consequences depending on the direction and magnitude of the error.**

Therefore, optimizing only for metrics such as RMSE or MAE does not necessarily produce the best operational decision.

---

# 💡 GridShield's Core Idea

GridShield moves from:

```text
        "What will demand be?"
```

to:

```text
        "What could demand be,
         how uncertain is the forecast,
         and what decision minimizes the associated risk?"
```

Instead of producing only one prediction, GridShield estimates multiple conditional quantiles.

### Example

```text
                  Demand Forecast
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
        Q10            Q50           Q90
     Lower Case      Median       Upper Case
       470 MW         500 MW        535 MW
          └─────────────┼─────────────┘
                        ▼
                Uncertainty Range
                        │
                        ▼
                 Cost / Risk Model
                        │
                        ▼
                Decision Support
```

---

# 🧠 Technical Approach

GridShield follows a complete forecasting and decision pipeline:

```text
Historical Load Data
        │
        ▼
Data Cleaning
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Feature Engineering
        │
        ├── Time Features
        ├── Lag Features
        ├── Rolling Statistics
        └── Calendar Features
        │
        ▼
LightGBM Quantile Regression
        │
        ├── Q10
        ├── Q50
        └── Q90
        │
        ▼
Probabilistic Load Forecast
        │
        ▼
Cost / Penalty Evaluation
        │
        ▼
Risk-Aware Optimization
        │
        ▼
Final Business Recommendation
```

---

# 📊 Why Quantile Regression?

Traditional regression estimates a single expected value:

[
\hat{y}=E[Y|X]
]

GridShield instead estimates conditional quantiles:

[
Q_{\tau}(Y|X)
]

For example:

| Quantile | Interpretation         | Example |
| -------- | ---------------------- | ------: |
| Q10      | Lower-demand scenario  |  470 MW |
| Q50      | Median forecast        |  500 MW |
| Q90      | Higher-demand scenario |  535 MW |

This provides a **prediction interval** rather than a single point estimate.

### Why does this matter?

Suppose the model predicts:

```text
Q10 = 470 MW
Q50 = 500 MW
Q90 = 535 MW
```

The decision-maker now knows that demand uncertainty is approximately:

```text
470 MW ├──────────────────────┤ 535 MW
       │      500 MW          │
       │       Q50            │
       └──── Forecast Range ──┘
```

This additional information can be incorporated into operational and financial decisions.

---

# 🔬 Feature Engineering

The model uses historical demand patterns to capture both short-term and long-term dependencies.

## ⏰ Temporal Features

Examples include:

```text
Hour
Day of Week
Month
Week of Year
Weekend Indicator
```

These features allow the model to learn recurring consumption patterns.

---

## 🔄 Lag Features

Historical observations provide important signals for future demand.

Examples:

```text
Load(t-1)
Load(t-24)
Load(t-48)
Load(t-168)
```

Where:

```text
t-1   → Previous observation
t-24  → Previous day's corresponding period
t-48  → Two days earlier
t-168 → Previous week's corresponding period
```

---

## 📈 Rolling Statistics

Rolling features help capture local trends and volatility.

Examples:

```text
Rolling Mean
Rolling Maximum
Rolling Minimum
Rolling Standard Deviation
```

These features help the model distinguish between stable and volatile demand periods.

---

# 🌲 Why LightGBM?

GridShield uses **LightGBM** as the primary forecasting model because the problem is naturally suited to gradient-boosted decision trees.

Key advantages include:

* Efficient training on tabular data
* Strong nonlinear relationship modeling
* Effective handling of engineered temporal features
* Fast experimentation
* Native support for regression-based forecasting workflows
* Suitable for quantile-based prediction

---

# 💰 From Forecast Accuracy to Cost Optimization

One of the central ideas behind GridShield is:

> **The most accurate forecast is not always the most economically useful forecast.**

Consider two models:

```text
Model A
RMSE = 20
Penalty Exposure = ₹X

Model B
RMSE = 22
Penalty Exposure = ₹0.75X
```

A purely statistical evaluation might prefer Model A.

A business decision-maker may prefer Model B.

GridShield therefore considers both:

### Model Performance

* MAE
* RMSE
* Quantile / Pinball Loss

### Business Impact

* Penalty exposure
* Forecasting cost
* Risk associated with demand deviations
* Cost reduction versus baseline

This creates a bridge between **machine learning performance and business decision quality**.

---

# ⚠️ Handling Regime Shifts

Real-world systems do not remain static.

A forecasting strategy that works under one set of conditions may become suboptimal after a structural change.

GridShield therefore follows a recalibration mindset:

```text
Baseline Situation
       │
       ▼
Initial Model
       │
       ▼
Structural Shock
       │
       ├── Demand Change
       ├── Cost Change
       ├── Policy Change
       ├── Operational Constraint
       └── Other Structural Change
       │
       ▼
Diagnose Impact
       │
       ▼
Recalibrate Model
       │
       ▼
Re-estimate Risk
       │
       ▼
Re-optimize Decision
```

This is particularly important in the DECODE X framework, where the case evolves through a **baseline case, regime shift, and final constrained directive**.

The objective is therefore not simply to build a good model once, but to maintain **consistency of reasoning when the underlying environment changes**.

---

# 🔁 Decision Framework

GridShield's decision framework can be summarized as:

```text
             ┌─────────────────┐
             │ Historical Data │
             └────────┬────────┘
                      ▼
             ┌─────────────────┐
             │ Baseline Model  │
             └────────┬────────┘
                      ▼
             ┌─────────────────┐
             │ Demand Forecast │
             └────────┬────────┘
                      ▼
             ┌─────────────────┐
             │ Uncertainty     │
             │ Estimation      │
             └────────┬────────┘
                      ▼
             ┌─────────────────┐
             │ Cost / Risk     │
             │ Assessment      │
             └────────┬────────┘
                      ▼
             ┌─────────────────┐
             │ Decision        │
             │ Optimization    │
             └────────┬────────┘
                      │
                New Conditions?
                      │
                ┌─────┴─────┐
               YES          NO
                │            │
                ▼            ▼
          Recalibrate     Execute
                │
                ▼
           Re-optimize
```

---

# 📉 Results

GridShield achieved approximately:

## **25% Reduction in Penalty Exposure**

compared with the baseline approach during evaluation.

The result highlights an important distinction:

```text
Traditional Forecasting
        ↓
Prediction Accuracy

GridShield
        ↓
Prediction
   +
Uncertainty
   +
Cost
   +
Risk
   ↓
Better Decision
```

---

# 📐 Evaluation Framework

GridShield evaluates the solution across two dimensions.

## 1. Statistical Performance

### MAE

Measures average absolute forecasting error.

[
MAE = \frac{1}{n}\sum_{i=1}^{n}|y_i-\hat{y}_i|
]

### RMSE

Penalizes larger forecasting errors more heavily.

[
RMSE =
\sqrt{
\frac{1}{n}
\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
}
]

### Quantile Loss

Evaluates the quality of probabilistic forecasts.

---

## 2. Decision Performance

The model is also evaluated based on:

```text
Forecast Error
      ↓
Demand Deviation
      ↓
Financial Exposure
      ↓
Penalty
      ↓
Total Cost
```

This ensures that model evaluation remains connected to the actual business objective.

---

# 🏗️ System Architecture

```text
┌──────────────────────────────────────────┐
│              Historical Data             │
└────────────────────┬─────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────┐
│          Data Preprocessing               │
│   Cleaning • Missing Values • Validation │
└────────────────────┬─────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────┐
│           Feature Engineering             │
│ Time • Lag • Rolling • Calendar Features │
└────────────────────┬─────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────┐
│       LightGBM Quantile Regression        │
│        Q10 • Q50 • Q90 Forecasts          │
└────────────────────┬─────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────┐
│          Uncertainty Estimation           │
└────────────────────┬─────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────┐
│          Cost / Penalty Model             │
└────────────────────┬─────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────┐
│       Risk-Aware Optimization             │
└────────────────────┬─────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────┐
│       Business Recommendation             │
└──────────────────────────────────────────┘
```

---

# 🧰 Technology Stack

| Layer           | Technology          |
| --------------- | ------------------- |
| Language        | Python              |
| ML Model        | LightGBM            |
| Forecasting     | Quantile Regression |
| Data Processing | Pandas, NumPy       |
| Visualization   | Matplotlib          |
| Analysis        | Jupyter Notebook    |
| Version Control | Git, GitHub         |

---

# 📂 Project Structure

```text
GridShield/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_feature_engineering.ipynb
│   └── 03_modeling.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── feature_engineering.py
│   ├── model.py
│   └── evaluation.py
│
├── models/
│   └── trained_models/
│
├── results/
│   ├── forecasts/
│   ├── metrics/
│   └── visualizations/
│
├── requirements.txt
└── README.md
```

---

# ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/GridShield.git
cd GridShield
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Running the Project

### Data preprocessing

```bash
python src/preprocessing.py
```

### Feature engineering

```bash
python src/feature_engineering.py
```

### Model training

```bash
python src/model.py
```

### Model evaluation

```bash
python src/evaluation.py
```

---

# 📊 Example Forecast Output

A typical probabilistic forecast can be represented as:

```text
Timestamp          Q10       Q50       Q90
------------------------------------------------
10:00 AM           470       500       535
11:00 AM           475       507       541
12:00 PM           488       518       552
01:00 PM           495       525       560
```

Instead of treating `525 MW` as an absolute truth, GridShield provides a range that allows decision-makers to reason about uncertainty.

---

# 🔮 Future Roadmap

### Data & Forecasting

* [ ] Incorporate real-time weather data
* [ ] Add additional exogenous variables
* [ ] Multi-horizon forecasting
* [ ] Probabilistic forecasting at multiple confidence levels

### Modeling

* [ ] Compare LightGBM with XGBoost
* [ ] Experiment with temporal deep-learning models
* [ ] Automated hyperparameter optimization
* [ ] Model explainability using SHAP

### Decision Intelligence

* [ ] Real-time cost optimization
* [ ] Renewable generation integration
* [ ] Battery/storage optimization
* [ ] Scenario simulation
* [ ] Automated regime-shift detection

### Deployment

* [ ] REST API
* [ ] Interactive forecasting dashboard
* [ ] Docker deployment
* [ ] Cloud deployment
* [ ] Automated model retraining

---

# 🌍 Potential Applications

GridShield's methodology can be extended beyond the original use case.

### ⚡ Smart Grids

Demand forecasting and reserve planning.

### 🔋 Energy Storage

Optimize charging and discharging decisions based on expected demand.

### ☀️ Renewable Energy

Coordinate uncertain demand with variable renewable generation.

### 🏭 Industrial Energy Management

Forecast industrial consumption and manage procurement risk.

### 💰 Energy Procurement

Reduce financial exposure caused by inaccurate demand forecasts.

---

# 🧩 What Makes GridShield Different?

| Traditional Forecasting | GridShield                |
| ----------------------- | ------------------------- |
| Point prediction        | Probabilistic prediction  |
| Focus on error          | Focus on error + cost     |
| Static model            | Recalibration-oriented    |
| Forecast-centric        | Decision-centric          |
| Single scenario         | Multiple demand scenarios |
| Accuracy-driven         | Risk-aware optimization   |

---

# 🏆 Competition Alignment

GridShield's methodology naturally maps to the core capabilities tested in **DECODE X 2026**:

```text
Analytical Diagnosis
        ↓
Baseline Forecasting
        ↓
Structural Shock
        ↓
Model Recalibration
        ↓
Impact Quantification
        ↓
Trade-off Analysis
        ↓
Constrained Optimization
        ↓
Executive Recommendation
```

The competition emphasizes **Diagnosis → Adaptation → Constrained Optimization**, with evaluation focused on analytical depth, re-optimization under shock, decision logic, systems thinking, and communication.

This makes GridShield more than an ML forecasting exercise—it is a framework for **adapting analytical models to changing business constraints and translating forecasts into decisions**.

---

# 📚 Methodology Summary

```text
INPUT
  │
  ├── Historical Electricity Demand
  └── Temporal Patterns
        │
        ▼
FEATURE ENGINEERING
  │
  ├── Lag Features
  ├── Rolling Features
  └── Calendar Features
        │
        ▼
MACHINE LEARNING
  │
  └── LightGBM Quantile Regression
        │
        ▼
FORECAST
  │
  ├── Q10
  ├── Q50
  └── Q90
        │
        ▼
UNCERTAINTY
        │
        ▼
COST & RISK ANALYSIS
        │
        ▼
OPTIMIZATION
        │
        ▼
BUSINESS DECISION
```

---

# 👨‍💻 Author

### Priyadarshan Satyam Bharti

**B.Tech — Electronics & Communication Engineering**
**Indian Institute of Information Technology, Bhagalpur**

Interested in:

* Machine Learning
* Data Analytics
* Backend Engineering
* AI Systems
* Optimization
* Data-Driven Decision Making

---

# ⭐ Final Takeaway

> **GridShield turns load forecasting into a decision intelligence problem.**

By combining **LightGBM, Quantile Regression, uncertainty estimation, and cost-aware optimization**, the system aims to answer three questions:

### 1. What is the expected demand?

### 2. How uncertain is that forecast?

### 3. What decision minimizes the resulting risk and cost?

**Predict → Quantify Uncertainty → Recalibrate → Optimize → Decide**

---

<p align="center">

### ⚡ GridShield — Forecast Smarter. Manage Risk. Optimize Decisions.

</p>
