<div align="center">

# 🌍 The Keeling Curve
### 68 Years of Atmospheric CO₂ Data Analysis

<img src="./keeling_curve_banner.png" alt="Keeling Curve Project Banner" width="100%">

<br>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=1000&color=2E8B57&center=true&vCenter=true&width=800&lines=Real-world+climate+data+analysis;68+years+of+atmospheric+CO%E2%82%82+measurements;Python+%7C+Pandas+%7C+Data+Visualization;Turning+scientific+data+into+meaningful+insights" alt="Typing SVG" />

<br>

![Python](https://img.shields.io/badge/Python-Data%20Analysis-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-150458?logo=pandas)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-green)
![Data](https://img.shields.io/badge/Data-Real%20World-success)
![Status](https://img.shields.io/badge/Project-Complete-brightgreen)

</div>

---

## 📌 Project Overview

This project explores nearly **68 years of atmospheric carbon dioxide measurements** using real publicly available scientific data from **NOAA** and **NASA**. The analysis follows the famous **Keeling Curve** from its first continuous measurements in **March 1958 through May 2026** and compares atmospheric CO₂ concentrations with global temperature anomaly data.

> **The goal:** transform a long-term scientific dataset into clear, meaningful, and visually engaging insights using Python.

---

## 🎯 What This Project Explores

```
Raw Scientific Data
        ↓
Data Validation & Cleaning
        ↓
Time-Series Analysis
        ↓
Trend & Growth Analysis
        ↓
CO₂ vs Temperature Comparison
        ↓
Professional Data Visualisations
        ↓
Insight Communication
```

The project demonstrates:

* 🧹 Real-world data cleaning and validation
* 📈 Time-series analysis
* 🍃 Seasonal pattern detection
* 🚀 Growth-rate analysis
* 🌡️ Correlation analysis
* 📊 Data visualisation
* 🔍 Data-quality investigation
* 📝 Clear communication of analytical findings

---

<div align="center">
<img src="./project_snapshot.png" alt="Project KPI Snapshot" width="900">
</div>

# 📊 Key Findings

| Metric                            |             Result |
| :--------------------------------- | -----------------: |
| 🌱 CO₂ — March 1958                |     **315.7 ppm**  |
| 🌍 CO₂ — May 2026                  |     **432.3 ppm**  |
| 📈 Total Increase                  |     **+116.6 ppm** |
| 📊 Percentage Increase             |         **+36.9%** |
| 🕰️ 1960s Annual Growth             |  **0.86 ppm/year** |
| 🚀 2020s Annual Growth             |  **2.67 ppm/year** |
| 🌡️ CO₂ ↔ Temperature Correlation   |         **r = 0.966** |

---

## 📈 1. A Strong Long-Term Rise in Atmospheric CO₂

Atmospheric CO₂ increased from approximately:

### **315.7 ppm → 432.3 ppm**

between **March 1958 and May 2026**, representing an increase of approximately **36.9%**.

---

## 🚀 2. The Rate of Increase Has Accelerated

The average annual growth rate increased from:

### **0.86 ppm/year → 2.67 ppm/year**

The data shows that atmospheric CO₂ is not only increasing — its average rate of growth has also become faster.

---

## 🍃 3. The Seasonal Cycle Is Visible

The monthly CO₂ record shows a repeating seasonal pattern. CO₂ typically falls during the Northern Hemisphere growing season as vegetation absorbs carbon dioxide and rises again later in the year.

---

## 🌡️ 4. CO₂ and Global Temperature Move Closely Together

Across the overlapping **1958–2025** period:

> ## **Correlation: r = 0.966**

This represents a strong statistical relationship between the two time series.

> ⚠️ **Correlation alone does not prove causation.**

---

# 📸 Data Visualisations

<div align="center">

### 🌍 The Keeling Curve
<img src="./visuals/01_keeling_curve.png" alt="Keeling Curve atmospheric CO₂ trend" width="850">

<br><br>

### 🍃 Seasonal CO₂ Cycle
<img src="./visuals/02_seasonal_cycle.png" alt="Seasonal atmospheric CO₂ cycle" width="850">

<br><br>

### 🚀 Decade-by-Decade Acceleration
<img src="./visuals/03_decade_acceleration.png" alt="CO₂ growth acceleration by decade" width="850">

<br><br>

### 🌡️ CO₂ vs Global Temperature
<img src="./visuals/04_co2_vs_temperature.png" alt="CO₂ compared with global temperature anomaly" width="850">

<br><br>

### ⏱️ CO₂ Milestone Timeline
<img src="./visuals/05_milestones.png" alt="Atmospheric CO₂ milestone timeline" width="850">

</div>

---

# 🗂️ Data Sources

| Dataset                              | Organisation                                                             | Coverage  |
| :------------------------------------ | :------------------------------------------------------------------------ | :--------- |
| Monthly Atmospheric CO₂ — Mauna Loa   | NOAA Global Monitoring Laboratory / Scripps Institution of Oceanography  | 1958–2026 |
| Global Mean Temperature Anomaly       | NASA GISS — GISTEMP v4                                                    | 1880–2025 |

---

# 🧹 Real-World Data Quality Challenge

The retrieved CO₂ dataset contained a mismatch between the expected column structure and the actual data fields. Instead of automatically trusting the imported headers, the data was:

```
Imported
   ↓
Inspected
   ↓
Compared with documented schema
   ↓
Columns re-mapped
   ↓
Validated
   ↓
Analysed
```

> 💡 **Never assume imported data is analysis-ready. Validate the structure before drawing conclusions.**

---

# 🛠️ Tech Stack

| Tool                    | Purpose                            |
| :----------------------- | :----------------------------------- |
| 🐍 **Python**            | Core analysis                       |
| 🐼 **Pandas**            | Data cleaning and manipulation       |
| 🔢 **NumPy**             | Numerical analysis                   |
| 📊 **Matplotlib**        | Data visualisation                   |
| 📓 **Jupyter Notebook**  | Interactive analysis                 |
| 🐙 **GitHub**            | Version control and documentation    |

---

# 🧠 Skills Demonstrated

Data Cleaning • EDA • Time-Series Analysis • Data Validation • Trend Analysis • Correlation Analysis • Data Visualisation • Scientific Data Interpretation

---

# 📁 Repository Structure

```
keeling-curve-climate-data-analysis/
│
├── keeling_curve_banner.png
├── project_snapshot.png
│
├── data/
├── notebooks/
├── scripts/
├── visuals/
│   ├── 01_keeling_curve.png
│   ├── 02_seasonal_cycle.png
│   ├── 03_decade_acceleration.png
│   ├── 04_co2_vs_temperature.png
│   └── 05_milestones.png
│
├── requirements.txt
└── README.md
```

---

# ▶️ Run the Project

```bash
git clone https://github.com/tasnem-tech/keeling-curve-climate-data-analysis.git
cd keeling-curve-climate-data-analysis
pip install -r requirements.txt
jupyter notebook notebooks/keeling_curve_analysis.ipynb
```

---

# ⚠️ Analytical Caveats

* **Correlation is not causation.** The correlation coefficient measures statistical association.
* **Mauna Loa is one monitoring location**, selected for its exceptionally long and carefully maintained record.
* At the time of analysis, **CO₂ data extends through May 2026** and **temperature data through 2025**.

---

# 💡 Why I Built This Project

Many beginner data analytics portfolios use familiar synthetic sales datasets. I wanted to work with something different:

> **Real data. Real data-quality challenges. Real long-term patterns. Real scientific questions.**

This project allowed me to practise transforming complex time-series data into clear visualisations and understandable insights.

---

<div align="center">

# 👩‍💻 About the Author

### **Tasnem Islam Prome**
**BSc (Hons) Applied Computing Student**
Data Analytics • Python • SQL • Power BI • Data Visualisation

<br>

[![GitHub](https://img.shields.io/badge/GitHub-tasnem--tech-black?logo=github)](https://github.com/tasnem-tech)

### ⭐ Thanks for visiting!

🌍

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer" width="100%">

</div>
