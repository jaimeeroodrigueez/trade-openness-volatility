# 📊 Trade Openness, GDP Volatility and Labour Market Stability

A descriptive cross-country analysis of the relationship between trade openness,
GDP volatility and unemployment across a global panel of countries (2000–2023),
motivated by current debates on **geoeconomic fragmentation** and declining
trade integration.

---

## 📋 Overview

This project was developed as part of the **Master in Economics with Data Science**
at the **University of Alicante** (2025–2026).

The objective is not to establish causality, but to explore how trade openness,
GDP volatility and labour market stability co-evolve across countries and over
time, deriving descriptive insights relevant for current discussions on
geoeconomic fragmentation and macroeconomic stability.

---

## 🔑 Key Results

- Trade openness and GDP volatility show a **weak positive correlation (0.093)**
  in pooled OLS, but the relationship is confounded by country heterogeneity
- In a **two-way fixed effects model** (country + year FEs, clustered SE):
  - A 10pp increase in trade openness is associated with ~**3.1% higher volatility**
  - A 10pp increase in unemployment is associated with ~**24.3% higher volatility**
- The low within-R² confirms that most volatility is driven by episodic shocks
  and factors not captured by openness and unemployment alone
- Results motivate future work on **geopolitical bloc analysis** and
  **causal identification via IV**

---

## 📁 Repository Structure
📦 trade-openness-volatility/
├── 📓 trade_openness_volatility_analysis.ipynb  ← Full analysis pipeline
├── 📄 SDG_0852_SEX_AGE_RT_A.csv                 ← ILO unemployment data
└── 📄 README.md

---

## 🗂️ Notebook Structure

| Section | Focus |
|---------|-------|
| **1. Introduction** | Motivation and research objective |
| **2. Data Sources** | World Bank WDI + ILO ILOSTAT |
| **3. Data Extraction** | API calls to World Bank and ILO |
| **4. Data Cleaning** | Missing values, unbalanced panel handling |
| **5. Data Transformation** | Trade openness index, rolling GDP volatility (5-year window) |
| **6. Data Integration** | Country-year panel merge (WB + ILO) |
| **7. EDA** | Distributions, scatter plots, correlation matrices |
| **8. Regression Analysis** | Two-way FE model with clustered standard errors |
| **9. Critical Reflection** | Limitations and future research directions |

---

## ⚙️ How to Run

The notebook runs on **Google Colab** or any local Jupyter environment.
World Bank data is downloaded automatically via API.
The ILO dataset (`SDG_0852_SEX_AGE_RT_A.csv`) must be in the same directory.

```bash
pip install pandas-datareader wbgapi pyfixest
```

---

## 📦 Libraries
pandas
numpy
pandas-datareader
wbgapi
pyfixest
matplotlib
seaborn

---

## 📊 Data Sources

| Dataset | Source | Description |
|---------|--------|-------------|
| Trade & GDP data | [World Bank WDI](https://data.worldbank.org) | Exports, imports, GDP growth (2000–2023) |
| Unemployment | [ILO ILOSTAT](https://ilostat.ilo.org) | Unemployment rate, 15+ population (2000–2023) |

---

## 🔬 Methodology

- **Trade openness** = (Exports + Imports) / GDP
- **GDP volatility** = Rolling standard deviation of annual GDP growth
  (5-year window, min 4 observations)
- **Regression** = Two-way fixed effects (country + year) with
  standard errors clustered at the country level
- **Panel** = Unbalanced, ~150 countries, 2000–2023

---

## 💡 Future Research Directions

- Split sample into **Advanced Economies vs Emerging Markets**
- **Geopolitical bloc analysis** — classify countries by UN voting patterns
  or trade treaty networks to study "friend-shoring" stability costs
- Incorporate **Strategic Resource Dependency** (critical minerals, energy)
- Use **Instrumental Variables (IV)** for causal identification

---

## 👤 Author

**Jaime Á. Rodríguez Almendros**
Master in Economics with Data Science · University of Alicante
[jara21@alu.ua.es](mailto:jara21@alu.ua.es)
