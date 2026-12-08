<div align="center">

# 🛡️ Credit Card Fraud Detector

### Catching 1 fraud in 580 transactions, and proving it honestly

![Python](https://img.shields.io/badge/PYTHON-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/SCIKIT--LEARN-MODELS-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LIGHTGBM-BOOSTING-2E8B57?style=for-the-badge)
![SHAP](https://img.shields.io/badge/SHAP-EXPLAINABLE-8A2BE2?style=for-the-badge)
![MLflow](https://img.shields.io/badge/MLFLOW-TRACKING-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Kezia1403/credit-card-fraud-detector/blob/main/notebooks/fraud_detector.ipynb)

**Dataset:** [Credit Card Fraud Detection (Kaggle, mlg-ulb)](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

</div>

---

## 🧠 The Problem We're Solving

Most beginner fraud models report **99.8% accuracy** and look brilliant. They are not: a model that says "not fraud" every time scores the same, and catches nothing.

| Dataset fact | Value |
|---|---|
| Transactions | 284,807 over two days (Sept 2013) |
| Fraud cases | 492 (0.17%) |
| Accuracy of a model that never flags fraud | 99.83% |

This project avoids three blind spots that most tutorials miss.

### ⚡ Blind Spot 1: Accuracy Lies

When 99.8% of transactions are legitimate, accuracy rewards doing nothing. An honest model must be judged on:

> *"Of the fraud that exists, how much did I catch, and how many of my alerts were real?"*

That is **PR-AUC** and **recall at a fixed precision**, not accuracy.

### ⏳ Blind Spot 2: The Future Is Not Random

Real models are trained on the past and used on the future. A random split lets the model see transactions from the same period it is tested on, which overstates performance. Here the data is **split by time**: train on early rows, test on later rows.

### 💰 Blind Spot 3: Mistakes Do Not Cost the Same

Missing a fraud costs far more than reviewing a false alarm, so the default threshold of 0.5 is arbitrary. The threshold is chosen to minimise:

```
cost = (missed frauds x 100) + (false alarms x 5)
```

These costs are assumptions for this project, not real bank figures.

---

## ⚙️ How It Works

```mermaid
flowchart LR
    A[Load and sort by time] --> B[Time split 64 / 16 / 20]
    B --> C[Scale on train only]
    C --> D[Train and compare models]
    D --> E[Cost-based threshold on validation]
    E --> F[SHAP and MLflow]
```

| Step | What happens |
|---|---|
| 1 | Sort by `Time`, then split: first 64% train, next 16% validation, last 20% test |
| 2 | Fit the scaler on train only. Apply SMOTE on train only, to avoid leakage |
| 3 | Train a baseline, logistic regression, random forest and LightGBM, with class weights or SMOTE |
| 4 | Choose the cost-minimising threshold on the validation slice, then apply it once to test |
| 5 | Explain predictions with SHAP. Log every run in MLflow and save the best model |

---

## 🏆 Results

Measured on the **time-ordered test set** (the latest 20% of transactions).

| Model | PR-AUC | ROC-AUC | Recall @ 80% precision | F1 @ 0.5 | Accuracy |
|---|---:|---:|---:|---:|---:|
| 🥇 **Random Forest (class weight)** | **0.8063** | 0.9692 | **0.7733** | **0.8031** | 0.9996 |
| LightGBM (SMOTE) | 0.7811 | 0.9635 | 0.7467 | 0.7794 | 0.9995 |
| Logistic Regression (SMOTE) | 0.7426 | 0.9822 | 0.6933 | 0.1244 | 0.9837 |
| Logistic Regression (class weight) | 0.7368 | 0.9843 | 0.7067 | 0.1185 | 0.9828 |
| LightGBM (scale_pos_weight) | 0.0411 | 0.8073 | 0.0000 | 0.1172 | 0.9876 |
| Baseline (never fraud) | 0.0013 | 0.5000 | 0.0000 | 0.0000 | 0.9987 |

### 🔍 What the numbers say

- **Random Forest with class weights was best.** It caught **77.3%** of fraud at 80% precision, versus 70.7% for logistic regression.
- **Accuracy hides everything.** The never-fraud baseline scores 0.9987 accuracy and catches no fraud.
- **ROC-AUC flattered weaker models.** Logistic regression has the highest ROC-AUC (0.984) but only 0.12 F1 at the default threshold, so it raises far too many false alarms.
- **One model failed.** LightGBM with `scale_pos_weight` reached 0.041 PR-AUC, while the same model on SMOTE data reached 0.781. The cause is untested. Heavy upweighting of the rare class is the likely reason.

### 💵 Cost-based threshold

| Threshold | Test cost |
|---|---|
| Default 0.5 | [N] |
| Cost-optimal ([N]) | [N] |

<!-- TODO: fill from notebook cell 8 output, then delete this comment -->

### 📊 Plots

![PR curves](assets/pr_curves.png)
![Confusion matrix](assets/confusion_matrix.png)
![SHAP summary](assets/shap_summary.png)

---

## 🚀 Getting Started

```bash
git clone https://github.com/Kezia1403/credit-card-fraud-detector.git
cd credit-card-fraud-detector
pip install -r requirements.txt
```

Or click the **Open in Colab** badge, add `KAGGLE_USERNAME` and `KAGGLE_KEY` under Colab Secrets (key icon), and run all cells. The CSV is not committed; the notebook downloads it.

## 📁 Project Structure

```
credit-card-fraud-detector/
├── notebooks/fraud_detector.ipynb
├── assets/            # charts and results.csv
├── requirements.txt
└── README.md
```

---

## 📚 What I Learned

- Why accuracy misleads on imbalanced data, and why PR-AUC is more honest
- Why scaling and resampling must happen after the split (leakage)
- Why random splits overstate performance on time-ordered data
- That the right threshold depends on business cost, not on 0.5
- The same LightGBM model scored 0.04 PR-AUC with class weighting and 0.78 with SMOTE, so a technique that works for one model can fail badly for another

## ⚠️ Limits and Risks

- The data covers two days in September 2013, so results may not hold on current fraud patterns.
- Features are anonymised (PCA), so explanations show V1, V2 and so on, not real-world meaning, and fairness across customer groups cannot be tested.
- The test period has few fraud cases, so metrics are noisy.
- The best model was picked by its test-set PR-AUC, which slightly favours it. A cleaner design would pick on validation data.
- Cost values are assumptions.
- This is a learning project, not a production fraud system.

## 🔮 Next Steps

- FastAPI endpoint returning the same score as the notebook
- Fix and retest LightGBM with a tuned class weight
- Drift monitoring and probability calibration

## 🙏 Credits

Dataset by the Machine Learning Group, ULB (via Kaggle). Approach follows the *Python & AI Project Track* plan. What I changed: time-based split with a validation slice, SMOTE on training data only, cost-based threshold, SHAP explanations and MLflow tracking.

## 📄 License

MIT
