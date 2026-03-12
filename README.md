# Network Intrusion Detection System
### AI-Based Threat Classification using Machine Learning

A supervised machine learning system that automatically classifies network traffic as **benign or malicious**, functioning as an Intrusion Detection System (IDS). Trained and evaluated on the publicly available **UNSW-NB15** dataset.

---

## 📌 Problem Statement

Cybersecurity threats are rapidly increasing in modern digital systems. Manual monitoring of network traffic is inefficient and error-prone. This project automates threat detection using machine learning to identify malicious activity in real time.

---

## 🎯 Objective

- Analyze and preprocess the UNSW-NB15 network traffic dataset
- Train multiple ML models and compare their performance
- Implement a Neural Network (MLP) to capture nonlinear patterns
- Evaluate models using industry-standard cybersecurity metrics

---

## 🛠 Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| ML Library | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Environment | Jupyter Notebook |

---

## 📂 Project Structure

```
├── AI Based Network Intrusion Detection System.ipynb   # Full ML pipeline
├── README.md
└── dataset/               # Place UNSW-NB15 parquet files here
    ├── UNSW_NB15_training-set.parquet
    └── UNSW_NB15_testing-set.parquet
```

---

## ⚙️ Data Preprocessing

- Removed duplicate records
- Applied **One-Hot Encoding** for categorical features
- Applied **StandardScaler** for feature normalization
- Performed Exploratory Data Analysis (EDA) with correlation heatmaps and class distribution plots

---

## 🤖 Models Trained

| Model | Type |
|---|---|
| Logistic Regression | Linear |
| Decision Tree | Tree-based |
| Random Forest | Ensemble |
| K-Nearest Neighbors | Distance-based |
| Neural Network (MLP) | Deep Learning |

**Neural Network Architecture:**
- Input Layer → 128 neurons (ReLU) → 64 neurons (ReLU) → 32 neurons (ReLU) → Output (Sigmoid)

---

## 📊 Evaluation Metrics

- Accuracy
- Precision
- Recall *(critical in cybersecurity to minimize missed attacks)*
- F1-Score
- False Positive Rate
- ROC Curve & AUC

**Result:** Random Forest and Neural Network achieved the highest performance across all metrics.

---

## 📁 Dataset

**UNSW-NB15** — created by the Cyber Range Lab of UNSW Canberra.

Download from: [https://research.unsw.edu.au/projects/unsw-nb15-dataset](https://research.unsw.edu.au/projects/unsw-nb15-dataset)

Place the `.parquet` files in the root directory before running the notebook.

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/aadish241/Network-Intrusion-Detection.git
cd Network-Intrusion-Detection

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn pyarrow

# 3. Add dataset files to the root directory

# 4. Open the notebook
jupyter notebook "AI Based Network Intrusion Detection System.ipynb"
```

---

## 🔮 Future Improvements

- Hyperparameter tuning with GridSearchCV
- Deep learning implementation using TensorFlow/Keras
- Real-time network traffic detection pipeline
- Multiclass classification for specific attack types
