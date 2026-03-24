# 📱 Stress Detection via Smartphone Sensor Data

> A non-invasive stress detection system using smartphone accelerometer, gyroscope, and typing behavior data — achieving **~90% accuracy** with an optimized XGBoost pipeline.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Results](#results)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [References](#references)

---

## 🔍 Overview

Traditional stress detection relies on physiological sensors like ECG and EEG, which require wearable hardware and are often invasive. This project proposes a **cost-effective and user-friendly** alternative by leveraging data already available on everyday smartphones:

- 📐 **Motion sensors** — Accelerometer, Gyroscope, Gravity sensor
- ⌨️ **Typing behaviors** — Text length, key press count, touch density

The pipeline is designed with a **Leak-Free validation protocol** to ensure reproducible and scientifically valid results.

---

## 📊 Dataset

| Property | Value |
|---|---|
| Source | Sağbaş et al. (2020) — *Stress Perception Through Keyboard Typing Behavior* |
| Total Samples | **1,353** |
| Features | 42 numerical + 1 label column |
| Class Distribution | Calm: 675 (49.9%) / Stress: 678 (50.1%) |

**Feature Categories:**
- **Motion Sensors:** `Acc_X`, `Gyro_Mag`, `Grav_Z`, `RotVec_Acc`, `LinAcc_Mag`, ...
- **Writing Behaviors:** `Text_Length`, `Key_Press_Count`, `Touch_Count`, `Delete_Key_Count`, ...

Raw CSV files were standardized using a custom **Robust Data Ingestion Module** that eliminated the ~15% data loss typically caused by formatting inconsistencies, achieving **100% data utilization**.

---

## ⚙️ Methodology

### Data Splitting (Stratified)

| Split | Ratio | Purpose |
|---|---|---|
| Training | 64% | Model fitting |
| Validation | 16% | Hyperparameter tuning & feature selection |
| Test | 20% | Final evaluation (locked until the end) |

### Optimization Loop

The validation set was used to tune two key parameters:

- **Top K Features** — Evaluated over `K ∈ {15, 20, 25, 30, 35, 40}`
- **Decision Threshold** — Swept from `0.20` to `0.80` to maximize F1-Score

**Best configuration:** `K = 35`, `Threshold = 0.42`

### Final Evaluation Protocol

1. Training + Validation sets combined (80% of data) → Final model retrained
2. Final model evaluated once on the held-out Test set (20%)

### Multi-Seed Robustness

The entire pipeline was run **5 times** with different random seeds (`{1, 7, 13, 21, 42}`) to confirm that results are statistically stable and not due to chance.

### Candidate Algorithms

| Category | Algorithm |
|---|---|
| Distance-based | K-Nearest Neighbors (K-NN) |
| Neural | Multi-Layer Perceptron (MLP) |
| Ensemble (Bagging) | Random Forest, ExtraTrees |
| Ensemble (Boosting) | **XGBoost** ✅ *(recommended)* |

---

## 📈 Results

### Model Performance Comparison (Test Set)

| Model | Features | Accuracy | F1-Score |
|---|---|---|---|
| **XGBoost (Optimized)** | **Top 35** | **88.19%** | **0.8819** |
| XGBoost (Standard) | Top 15 | 88.19% | 0.8818 |
| XGBoost (Robust) | Top 35 | 87.82% | 0.8780 |
| XGBoost (Standard) | All 42 | 87.45% | 0.8744 |
| Random Forest | Top 15 | 84.87% | 0.8483 |
| ExtraTrees | All 42 | 83.76% | 0.8376 |
| Neural Network (MLP) | All 42 | 74.91% | 0.7490 |
| K-Nearest Neighbors | All 42 | 60.15% | 0.5985 |

### Multi-Seed Stability Analysis

| Seed | Best K | Threshold | Test Accuracy | Test F1 |
|---|---|---|---|---|
| 1 | 40 | 0.47 | 89.67% | 0.8947 |
| 7 | 30 | 0.39 | 88.56% | 0.8881 |
| 13 | 20 | 0.31 | 92.62% | 0.9296 |
| 21 | 25 | 0.50 | 88.56% | 0.8889 |
| 42 | 30 | 0.62 | 90.04% | 0.8933 |
| **AVG** | — | — | **89.89% (±1.6%)** | **0.8989** |

### Key Findings

- The generalization gap (Train vs. Validation accuracy) is only **8.29%**, confirming the model does not overfit.
- Top features driving predictions: `Text_Length`, `Age`, `RotVec_Acc`, `Gyro_Mag`, `Key_Press_Count`
- Using only **35 out of 42 features** outperforms the full-feature baseline, showing ~15-20% of features are noise.

---

## 🛠️ Installation

```bash
git clone https://github.com/ecesariyerr/StressDetectionProject.git
cd StressDetectionProject
```

**Requirements:**

```
pandas
numpy
scikit-learn
xgboost
matplotlib
seaborn
jupyter
```

---

## 🚀 Usage

Open and run the Jupyter notebook:

```bash
jupyter notebook main.ipynb
```

The notebook walks through the full pipeline:
1. Data loading & preprocessing
2. Exploratory data analysis
3. Leak-free train/validation/test split
4. Feature selection optimization (Top K sweep)
5. Threshold tuning
6. Final model training & evaluation
7. Multi-seed robustness testing
8. Feature importance visualization

---

## 📁 Project Structure

```
StressDetectionProject/
│
├── main.ipynb                     # Main notebook
├── processed_sensor_data.csv      # Auto-generated after first run
├── data/
│   ├── CALM/                      # Raw CSV files for calm state
│   └── STRESS/                    # Raw CSV files for stress state
└── README.md
```

---

## 📚 References

1. Sağbaş, E. A., Korukoglu, S., & Balli, S. (2020). Stress detection via keyboard typing behaviors by using smartphone sensors and machine learning techniques. *Journal of Medical Systems*, 44(4), 1–12.
2. Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python. *Journal of Machine Learning Research*, 12, 2825–2830.
3. Breiman, L. (2001). Random Forests. *Machine Learning*, 45(1), 5–32.
4. Chen, T., & Guestrin, C. (2016). XGBoost: A Scalable Tree Boosting System. *Proceedings of the 22nd ACM SIGKDD*, 785–794.

---

*YZ 311 Introduction to Data Science — Erciyes University, Department of Software Engineering*  
*Ece SARIYER — December 2025*
