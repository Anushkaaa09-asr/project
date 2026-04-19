# 🛡️ AI-Powered SIEM Dashboard

**Cybersecurity Threat Detection, Severity Scoring & Log Analytics**  
Dataset: CICIDS2017 | Models: Logistic Regression · Decision Tree · Random Forest

---

## 🚀 Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Launch the dashboard
streamlit run app.py
```

Then open **http://localhost:8501** in your browser.

---

## 📂 Dataset

Download any daily CSV from the CICIDS2017 dataset:  
https://www.unb.ca/cic/datasets/ids-2017.html

The file must contain a **`Label`** column with attack type strings.  
Example labels: `BENIGN`, `DDoS`, `PortScan`, `SSH-Patator`, `Bot`, etc.

---

## 🗺️ Page Guide

| Page | Description |
|------|-------------|
| 🏠 Home | Project overview and SIEM concepts |
| 📂 Upload Dataset | Upload CSV, preview data, see preprocessing summary |
| 📋 Traffic Logs | Browse/filter all records (by type, label, severity) |
| 📊 EDA / Analytics | Class imbalance, distributions, protocol chart, heatmap |
| 🤖 Model Training | Train LR/DT/RF, compare accuracy, confusion matrices, feature importance |
| 🔍 Threat Detection | Select or simulate a record → prediction + risk score + alert |
| 📄 Threat Report | Generate bulk report → download CSV + conclusion |

---

## ⚙️ How It Works

1. **Preprocessing** — removes duplicates, fills NaN with median, replaces ±inf, drops zero-variance features, Label-encodes targets, StandardScaler normalises features.  
2. **Training** — 80/20 stratified split; three classifiers trained; Random Forest chosen as final model.  
3. **Risk Scoring** — `Risk Score = (1 – P(BENIGN)) × 100`; maps to SAFE / LOW / MEDIUM / HIGH.  
4. **Severity Mapping** — BENIGN→SAFE · PortScan→LOW · Brute Force→MEDIUM · DoS/DDoS/Bot→HIGH.

---

## 🛠️ Requirements

- Python 3.9+
- streamlit, pandas, numpy, matplotlib, seaborn, scikit-learn
