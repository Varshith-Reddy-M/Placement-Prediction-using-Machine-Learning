# 🎓 Placement Prediction using Machine Learning

> Predict whether a student will be **Placed** or **Not Placed** based on academic and skill-based features — powered by Logistic Regression and visualized with Tableau.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [ML Pipeline](#-ml-pipeline)
- [Results](#-results)
- [Tableau Dashboard](#-tableau-dashboard)
- [How to Run](#-how-to-run)
- [Tech Stack](#-tech-stack)

---

## 🔍 Overview

Campus placement is a critical milestone for every engineering student. This project builds a **binary classification model** that predicts student placement outcomes using academic metrics, technical skills, and soft skills.

The end-to-end pipeline covers:
- 🧹 Data cleaning & preprocessing
- 📊 Exploratory Data Analysis (EDA)
- 🛠️ Feature Engineering
- 🤖 Model Training (Logistic Regression)
- 📈 Evaluation (Accuracy, AUC, ROC Curve, Confusion Matrix)
- 📉 Tableau dashboards for visual storytelling

---

## 📂 Dataset

**Raw Dataset:** `data.csv` &nbsp;|&nbsp; **Cleaned Dataset:** `data_clean.csv`

| Feature | Description |
|---|---|
| `student_id` | Unique student identifier |
| `cgpa` | Cumulative Grade Point Average |
| `internships` | Number of internships completed |
| `projects` | Number of projects done |
| `aptitude_marks` | Score in aptitude test |
| `softskills` | Soft skills rating (out of 5) |
| `placement_training` | Whether placement training was attended (Yes/No) |
| `coding_marks` | Score in coding assessment |
| `placement_status` | 🎯 Target — `Placed` / `NotPlaced` |

**Engineered Features:**

| Feature | Description |
|---|---|
| `ss_scaled` | Soft skills scaled to 100 (`softskills × 20`) |
| `total_score` | Composite score (`coding_marks + aptitude_marks + ss_scaled`) |

> 📦 Dataset size: **10,000 records** | After cleaning: **9,990 records**

---

## 🗂️ Project Structure

```
📁 placement-prediction/
├── 📓 Project.ipynb          # Full ML pipeline notebook
├── 📊 DS_Project.twb         # Tableau workbook with dashboards
├── 📄 data.csv               # Raw dataset
├── 📄 data_clean.csv         # Preprocessed & feature-engineered dataset
└── 📝 README.md              # You're here!
```

---

## ⚙️ ML Pipeline

### 1. 🧹 Data Cleaning
- Dropped rows with missing `student_id` or `placement_status`
- Filled missing numerical values with **column medians**
- Filled missing `placement_training` with **mode**
- Enforced correct data types for all columns

### 2. 📊 Exploratory Data Analysis
- **Placement Status Distribution** — bar chart of placed vs. not placed
- **CGPA Distribution** — histogram with 20 bins
- **CGPA vs Coding Marks** — scatter plot for correlation insight
- **Correlation Heatmap** — Seaborn heatmap across all numeric features

### 3. 🛠️ Feature Engineering
- Encoded `placement_training`: `Yes → 1`, `No → 0`
- Encoded `placement_status`: `Placed → 1`, `NotPlaced → 0`
- Created `ss_scaled = softskills × 20`
- Created `total_score = coding_marks + aptitude_marks + ss_scaled`

### 4. 🤖 Model Training
- **Algorithm:** Logistic Regression
- **Split:** 80% Train / 20% Test (`random_state=42`)
- **Scaling:** `StandardScaler` applied to features

### 5. 🔮 Prediction Function

A simple utility function to predict placement for any new student:

```python
predict_placement(
    cgpa=8.5,
    internships=2,
    projects=3,
    aptitude_marks=85,
    softskills=4.5,
    placement_training='Yes',
    coding_marks=90
)
# Output: 'Placed'
```

---

## 📈 Results

| Metric | Value |
|---|---|
| ✅ Accuracy | Evaluated on 20% test split |
| 📐 AUC Score | ROC-AUC computed via `roc_auc_score` |
| 📊 Confusion Matrix | Visualized with Seaborn heatmap |
| 📉 ROC Curve | Plotted with FPR vs TPR |

> Full evaluation output available inside `Project.ipynb`.

---

## 📉 Tableau Dashboard

The file `DS_Project.twb` contains interactive Tableau dashboards built on `data_clean.csv`, including:

- 📊 Placement rate breakdowns by CGPA ranges
- 🏅 Impact of placement training on outcomes
- 💻 Coding marks vs placement status distribution
- 🔢 Total score analysis across placed and non-placed students

<img width="1919" height="1079" alt="Screenshot 2026-04-20 233623" src="https://github.com/user-attachments/assets/c0eb5c7f-a5fe-4559-9897-1833e68bc767" />

<br>

> Open `DS_Project.twb` in **Tableau Desktop** or **Tableau Public** to explore the dashboards.

---

## 🚀 How to Run

### Prerequisites

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/your-username/placement-prediction.git
cd placement-prediction

# 2. Launch Jupyter Notebook
jupyter notebook Project.ipynb

# 3. Run all cells sequentially
# The notebook will:
# - Load and clean data.csv
# - Perform EDA
# - Train the Logistic Regression model
# - Display evaluation metrics
# - Export data_clean.csv
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| 🐍 Python 3.x | Core programming language |
| 📓 Jupyter Notebook | Development environment |
| 🐼 Pandas | Data manipulation |
| 🔢 NumPy | Numerical operations |
| 📊 Matplotlib & Seaborn | Data visualization |
| 🤖 Scikit-learn | ML model, scaling, evaluation |
| 📉 Tableau | Interactive dashboards |

---
