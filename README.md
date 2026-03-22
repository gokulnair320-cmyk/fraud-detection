#  Financial Fraud Detection System

A machine learning project for detecting fraudulent financial accounts and transactions using behavioral features, graph-based alert signals, and rule-based AML (Anti-Money Laundering) heuristics.

---

##  Project Structure

```
fraud-detection/
├── transaction.ipynb       # Main analysis and modelling notebook
├── accounts.csv            # Account-level data
├── alerts.csv              # AML alert data
├── transactions.csv        # Transaction-level data
├── requirements.txt        # Python dependencies
└── README.md               # Project documentation
```

---

##  What This Project Does

### 1. Feature Engineering
- Counts transactions sent/received per account
- Aggregates total amounts sent/received
- Computes average time gap between transactions
- Flags cycle-type AML alerts per account

### 2. Machine Learning Models
Trains and compares 7 classifiers using 5-fold cross-validation (F1 score):
- Logistic Regression
- Random Forest
- Gradient Boosting ✅ *(best performer)*
- SVM
- KNN
- XGBoost
- LightGBM

### 3. Explainability (SHAP)
- Global feature importance via SHAP summary plot
- Per-prediction explanations via SHAP force plots
- Human-readable fraud reason generation

### 4. Rule-Based AML Heuristics
- **Structuring Detection:** Flags accounts with multiple transactions just below ₹10 Lakhs within a 24-hour window
- **Dormant Account Reactivation:** Flags accounts inactive for 180+ days that resume with high-value transfers (₹5L+)

---

##  Getting Started

### Prerequisites
- Python 3.8+
- Jupyter Notebook or Google Colab

### Installation

```bash
git clone https://github.com/YOUR_USERNAME/fraud-detection.git
cd fraud-detection
pip install -r requirements.txt
jupyter notebook transaction.ipynb
```

### Data
Place the following CSV files in the project root before running:
- `accounts.csv`
- `alerts.csv`
- `transactions.csv`

---

##  Results

| Model | F1 Score (CV) |
|---|---|
| Gradient Boosting | Best |
| Random Forest | 2nd |
| XGBoost / LightGBM | Competitive |
| Logistic Regression | Baseline |

> Exact scores will vary by dataset. Run the notebook to see your results.

---

##  Tech Stack

| Library | Purpose |
|---|---|
| `pandas`, `numpy` | Data manipulation |
| `scikit-learn` | ML models & evaluation |
| `xgboost`, `lightgbm` | Gradient boosted trees |
| `shap` | Model explainability |
| `ydata-profiling` | Automated EDA reports |
| `matplotlib`, `seaborn` | Visualisation |

---

##  Key Concepts

- **Structuring / Smurfing:** Breaking large transactions into smaller ones to avoid detection thresholds — a classic AML red flag.
- **Dormant Account Reactivation:** Sudden high-value activity after long inactivity is a common money laundering pattern.
- **Cycle Alerts:** Graph-based alerts detecting circular fund flows between accounts.

---

##  Contributing

Pull requests are welcome. For major changes, please open an issue first.

---

