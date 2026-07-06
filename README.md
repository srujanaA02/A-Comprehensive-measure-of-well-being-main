<div align="center">

# 🌍✨ HDI Predictor

### Machine Learning–Powered Flask Web App for Human Development Index Prediction

<img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Flask-Web%20Framework-000000?style=for-the-badge&logo=flask&logoColor=white" />
<img src="https://img.shields.io/badge/Scikit--Learn-ML%20Model-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />
<img src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" />

<img src="https://img.shields.io/badge/R²_Score-99.47%25-brightgreen?style=flat-square" />
<img src="https://img.shields.io/badge/MAE-0.0098-blue?style=flat-square" />
<img src="https://img.shields.io/badge/RMSE-0.0122-blue?style=flat-square" />
<img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" />

*A sleek, glassmorphic dashboard that predicts a country's Human Development Index from its core development indicators — powered by Linear Regression.*

</div>

<br>

## ✨ Overview

**HDI Predictor** combines a trained regression model with a polished, modern web interface to estimate a country's **Human Development Index (HDI)** in real time. Prefill data for 36 countries, explore rich EDA visualizations, and export beautifully formatted prediction reports — all wrapped in a responsive, theme-aware UI.

<br>

## 🚀 Key Features

<table>
<tr>
<td width="50%" valign="top">

### 🧠 ML Predictions
Predicts HDI using four core dimensions:
- ❤️ Life Expectancy at Birth
- 🎓 Expected Years of Schooling
- 📚 Mean Years of Schooling
- 💰 GNI Per Capita (PPP $)

### 🌐 Interactive Dashboard
Global dataset metrics, dataset summaries, and inline data plots at a glance.

### 🏳️ Country Prefill
Auto-load real-world metrics for any of **36 countries** with one click.

</td>
<td width="50%" valign="top">

### 📊 EDA Viewer
Tabbed views for Correlation Heatmap, Feature Distributions & GNI Scatter plots.

### 🎯 Rich Result Details
Category classification, animated progress bars, and tailored policy recommendations.

### 🕓 Prediction History
Local `localStorage`-based history with CSV export & one-click cleanup.

</td>
</tr>
</table>

<div align="center">

🌓 **Glassmorphic Light/Dark Theme**  &nbsp;•&nbsp;  🖨️ **Print-Ready PDF Reports**

</div>

<br>

## 🛠 Tech Stack

<div align="center">

| Layer | Technologies |
|:---:|:---|
| 🐍 **Language** | Python 3 |
| 🌐 **Web Framework** | Flask |
| 🤖 **Data & ML** | NumPy · Pandas · Scikit-Learn (Linear Regression) · Joblib |
| 📈 **Visualization** | Matplotlib · Seaborn |
| 🎨 **Frontend** | HTML5 · CSS3 · JavaScript · Bootstrap 5 · Font Awesome |

</div>

<br>

## 📂 Project Structure

```text
hdi_predictor/
│
├── dataset/                  # Dataset directory
│   ├── hdi_raw.csv           # Raw downloaded time-series indices
│   └── hdi_processed.csv     # Preprocessed panel format dataset
│
├── models/                   # Serialized ML assets
│   ├── hdi_model.pkl         # Trained Scikit-Learn Linear Regression model
│   ├── scaler.pkl            # StandardScaler binary
│   └── evaluation_report.txt # Model parameters and coefficient list
│
├── static/                   # Static web assets
│   ├── css/style.css         # Modern Glassmorphic CSS with Light/Dark support
│   ├── js/script.js          # Theme switcher, syncing sliders, and cache history
│   └── plots/                # Matplotlib / Seaborn visualization plots
│       ├── correlation_matrix.png
│       ├── hdi_distribution.png
│       └── gni_vs_hdi_scatter.png
│
├── templates/                # Jinja2 HTML templates
│   ├── base.html              # Base shell (navigation, sidebar, loading overlay)
│   ├── index.html             # Main dashboard and input form
│   ├── result.html            # Prediction score, classification, and guidelines
│   ├── about.html              # Mathematical formulas and model coefficients
│   ├── 404.html                 # Custom page not found error template
│   └── 500.html                 # Custom internal server error template
│
├── tests/                    # Testing suite package
│   ├── test_app.py            # Routes, handlers, and form validation tests
│   └── test_model.py          # Preprocessing pipeline and ML prediction tests
│
├── app.py                    # Flask server entrypoint
├── config.py                 # Application configuration settings
├── train_model.py            # ML pipeline (download, clean, plot, train, serialize)
├── requirements.txt          # Python package dependencies
└── .gitignore                # Git exclusion rules
```

<br>

## ⚡ Quick Start

### 1️⃣ Clone or Copy the Repository
```bash
git clone https://github.com/srujanaA02/A-Comprehensive-measure-of-well-being-main.git
```

### 2️⃣ Set Up a Virtual Environment *(optional, recommended)*
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3️⃣ Install Dependencies
```bash
python -m pip install -r requirements.txt
```

### 4️⃣ Run the ML Pipeline
Downloads raw UN records, generates EDA plots, and trains the regression model:
```bash
python train_model.py
```

### 5️⃣ Launch the App 🎉
```bash
python app.py
```

> 🌐 Visit **http://127.0.0.1:5000/** in your browser to explore the dashboard.

<br>

## 🧪 Running Unit Tests

```bash
python -m unittest discover -s tests
```

<br>

## 📈 Model Performance

<div align="center">

| Metric | Score | 💡 What it Means |
|:---:|:---:|:---|
| **R² Score** | `99.47%` | Excellent fit to the mathematical index |
| **MAE** | `0.0098` | Very low average prediction deviation |
| **RMSE** | `0.0122` | Strong generalization on unseen data |

*Evaluated on a held-out 20% test split (80/20 partition)*

</div>

<br>

Video Demo : https://youtu.be/HG24NOYMle0

