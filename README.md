# 📈 Trader Behavior & Fear/Greed Analysis

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Finance](https://img.shields.io/badge/Domain-Finance%20%26%20Trading-gold?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-2ecc71?style=for-the-badge)

**Analyzing how trader behavior shifts under different market sentiment conditions — correlating Fear & Greed Index signals with per-trader account activity.**

</div>

---

## 📋 Table of Contents
- [Overview](#-overview)
- [Project Structure](#-project-structure)
- [Datasets](#-datasets)
- [Methodology](#-methodology)
- [Deliverables](#-deliverables)
- [Getting Started](#-getting-started)
- [How to Run](#-how-to-run)

---

## 🔍 Overview

Markets move on emotion as much as fundamentals. This project investigates how the **Fear & Greed Index** — a widely used market sentiment indicator — correlates with real trader behavior across accounts.

The analysis is split into two parts:

- **Part A** — Data preparation: loading, cleaning, timestamp conversion, and computing key daily metrics per trader and account
- **Part B** — Analysis & insights: behavioral pattern detection, sentiment-driven strategy analysis, and actionable recommendations

---

## 📁 Project Structure

```
trader-behavior-fear-greed/
│
├── notebooks/
│   ├── PartA_Data_Preparation.ipynb       # Data loading, cleaning & metric computation
│   └── PartB_Analysis_and_Insights.ipynb  # Behavioral analysis & strategy insights
│
├── data/
│   ├── historical_data.csv                # Per-trader historical transaction data
│   └── fear_greed.csv                     # Daily Fear & Greed Index values
│
└── README.md
```

---

## 🗂️ Datasets

| File | Description |
|------|-------------|
| `historical_data.csv` | Per-trader/account transaction records with timestamps |
| `fear_greed.csv` | Daily Fear & Greed Index values (0 = Extreme Fear → 100 = Extreme Greed) |

> ⚠️ Make sure both CSVs are present in the `data/` folder before running the notebooks.

---

## ⚙️ Methodology

```
historical_data.csv          fear_greed.csv
        │                           │
        ▼                           ▼
┌───────────────────┐    ┌─────────────────────┐
│  Data Cleaning    │    │  Timestamp Alignment │
│  & Normalization  │    │  & Index Mapping     │
└────────┬──────────┘    └──────────┬──────────┘
         │                          │
         └────────────┬─────────────┘
                      ▼
         ┌────────────────────────┐
         │  Per Trader / Account  │
         │  Daily Metric          │
         │  Computation           │
         └────────────┬───────────┘
                      │
                      ▼
         ┌────────────────────────┐
         │  Behavioral Analysis   │
         │  by Sentiment Zone     │
         │                        │
         │  Extreme Fear  🔴      │
         │  Fear          🟠      │
         │  Neutral       🟡      │
         │  Greed         🟢      │
         │  Extreme Greed 💹      │
         └────────────┬───────────┘
                      │
                      ▼
         ┌────────────────────────┐
         │  Insights & Strategy   │
         │  Recommendations       │
         └────────────────────────┘
```

---

## 📦 Deliverables

| Deliverable | Description |
|-------------|-------------|
| `PartA_Data_Preparation.ipynb` | Clean data pipeline with timestamp conversion and daily metrics per trader |
| `PartB_Analysis_and_Insights.ipynb` | Behavioral patterns, sentiment correlation, visualizations |
| `README.md` | Setup instructions and methodology summary |
| Insights write-up | Embedded markdown in Part B with findings and strategy recommendations |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- Both CSV files in the `data/` folder

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/ymanoj7745-lgtm/trader-behavior-fear-greed.git
cd trader-behavior-fear-greed

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn
```

---

## ▶️ How to Run

1. Make sure your working directory is the **project root**
2. Confirm `data/historical_data.csv` and `data/fear_greed.csv` are present
3. Open and run notebooks **top to bottom** in order:

```
Step 1 → notebooks/PartA_Data_Preparation.ipynb
Step 2 → notebooks/PartB_Analysis_and_Insights.ipynb
```

All file paths use relative references from the project root — no path changes needed.

---

## 🛠️ Tech Stack

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading, cleaning, merging, aggregation |
| `numpy` | Numerical computation |
| `matplotlib` | Plotting and visualizations |
| `seaborn` | Statistical charts and heatmaps |

---

## 📄 License

This project is licensed under the MIT License.

---

<div align="center">
When the market fears, smart traders prepare. 📊
</div>
