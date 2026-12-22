# 🌍 EcoForecast: North Africa Macro-Financial Monitor (2015–2025)

> **“Beyond the Fed Rate: How Does the Strong Dollar Reshape Macro-Financial Resilience in North Africa?”**

[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)](https://www.python.org/)
[![Stata](https://img.shields.io/badge/Econometrics-PanelOLS-red)](https://www.stata.com/)
[![Power BI](https://img.shields.io/badge/BI-Power%20BI-yellow?logo=powerbi)](https://powerbi.microsoft.com/)

---

## 📌 Executive Summary

**EcoForecast** is an end-to-end macroeconomic, econometric, and business-intelligence ecosystem designed to assess how global financial shocks—specifically **US Dollar strength (DXY)** and **monetary policy (Fed Rate)**—transmit to the macro-financial resilience of five North African economies: **Algeria, Egypt, Libya, Morocco, and Tunisia (2015–2025)**.

Unlike purely theoretical frameworks, this project combines:
1. **Econometric Modeling (PanelOLS with Fixed Effects + ADF Stationarity Tests)**
2. **Interactive Power BI Stress-Testing Dashboard (26 Risk Lenses, 2015–2025 + 2026–2030 Scenarios)**
3. **Country-Specific Economic "DNA" Narratives**

**Core Empirical Finding:**  
The **US Dollar Index (DXY)**—rather than the Fed Rate directly—acts as the primary transmission channel of global shocks to North Africa’s external buffers and debt dynamics (**p-value = 0.0156**). Furthermore, shocks are **asymmetric**: hydrocarbon exporters (Algeria, Libya) face terms-of-trade and fiscal volatility, while trade/services importers (Morocco, Tunisia, Egypt) face external financing, imported inflation, and FX reserve pressures.

---
## 📊 Dashboard Snapshots (Power BI — 8 Pages in Sequential Order)

### 1. Home — Regional Overview (All Economies)
![Home – Regional Macro-Financial Overview](screenshots/01_home.png.png)
*Home (All): Regional aggregates, global drivers (Brent, Fed Rate, USD Index), and econometric validity table.*

### 1b. Home — Dynamic Country Drill-Down (Algeria)
![Home – Algeria Dynamic View](screenshots/01b_home_algeria.png.png)
*Home (Algeria selected): Cards, narrative, and charts update dynamically by country.*

### 2. Algeria — Economic DNA
![Algeria DNA](screenshots/02_algeria_dna.png.png)
*Algeria: Hydrocarbon resilience, current account deficit, energy dependency, and FX buffers.*

### 3. Morocco — Economic DNA
![Morocco DNA](screenshots/03_morocco_dna.png.png)
*Morocco: Trade openness, FDI inflows, manufacturing value added (MVA), and exchange-rate sensitivity.*

### 4. Tunisia — Economic DNA
![Tunisia DNA](screenshots/04_tunisia_dna.png.png)
*Tunisia: Gross debt (>70% GDP), services & tourism receipts, and external liquidity buffers.*

### 5. Libya — Economic DNA
![Libya DNA](screenshots/05_libya_dna.png.png)
*Libya: Oil revenue volatility, hydrocarbon dependence, and liquidity/debt dynamics.*

### 6. Egypt — Economic DNA
![Egypt DNA](screenshots/06_egypt_dna.png.png)
*Egypt: Suez Canal revenue, FDI base effects, CPI inflation, and foreign currency sources.*

### 7. Regional Analysis — Composite Stress Score & Risk Ranking
![Regional Analysis](screenshots/07_Regional_Analysis.png.png)
*Regional Analysis: Composite Stress Score (0–100), dynamic narrative, risk ranking, and external debt vs. FX reserves matrix.*

### 8. Forecast Scenario — Oil Shock Simulation (2026–2030)
![Forecast Scenario – Morocco Oil Shock -50%](screenshots/08_forecast_Scenario.png.png)
*Forecast Scenario: Interactive oil-shock slider (±50%), projection bands, and asymmetric transmission for net exporters vs. net importers.*

---

## 🚀 Explore the Live Project

- **📝 Full Article & Policy Note (Medium):** [Beyond the Fed Rate: How Does the Strong Dollar Reshape Macro-Financial Resilience in North Africa?](https://medium.com/@mcherroud12/beyond-the-fed-rate-how-does-the-strong-dollar-reshape-macro-financial-resilience-in-north-africa-598ac25c2810)
- **📈 Interactive Econometric Report (Python):**
  - [Jupyter Notebook](EcoForecast_Econometric_Analysis.ipynb)
  - [HTML Export (GitHub Pages)](https://mohamed-eco.github.io/EcoForecast-Analysis/)
- **📊 Power BI Dashboard:**  
  *Full interactive `.pbix`, PDF report, and 60-second demo video are available upon request (or via the portfolio post).*
- **💾 Dataset:**  
  [Master Micro-Final Dataset (Excel)](Master_Micro_DATA_Finale.xlsx)

---

## 🧠 Country-Specific Economic DNA

| Country | Structural Focus | Key Vulnerability / Transmission Channel |
|---|---|---|
| 🇩🇿 **Algeria** | Hydrocarbon Resilience & FX Buffers | Oil price volatility, fiscal dependence, import substitution |
| 🇲🇦 **Morocco** | Trade Openness & FDI Sensitivity | Eurozone demand, energy import bill, manufacturing base (MVA) |
| 🇹🇳 **Tunisia** | Tourism & Eurozone Linkage | External financing pressure, sovereign debt (>70% GDP), FX reserves |
| 🇱🇾 **Libya** | Oil Production Volatility | Hydrocarbon concentration, liquidity/security shocks, volatile buffers |
| 🇪🇬 **Egypt** | Suez Canal Revenue & Imported Inflation | USD debt burden, import costs, inflation pass-through, base-year effects |

---

## ⚙️ Tech Stack & Methodology

- **Data Preprocessing & Visualization:** Python (`Pandas`, `Seaborn`, `Matplotlib`, `Statsmodels`)
- **Econometric Analysis:** Stata (`PanelOLS` with Fixed Effects) & Python (`statsmodels`)
- **Business Intelligence & Storytelling:** Power BI (`DAX`, dynamic narratives, custom visuals, sensitivity bands)
- **Web Deployment:** GitHub Pages (HTML export from Jupyter Notebook)

### 1. Econometric Specification
- Panel Fixed-Effects regression across 5 economies (2015–2025)
- Stationarity verified via Augmented Dickey-Fuller (ADF) tests
- Key test: Transmission of DXY vs. Fed Rate to external resilience indicators (FX reserves, current account, debt ratios)
- **p-value = 0.0156** supporting DXY as the dominant channel

### 2. Stress-Testing & Risk Scoring Framework (Power BI)
- **26 Macro-Financial Risk Lenses:** Inflation, Current Account (% GDP and USD), Gross/External Debt, FX Reserves, Exchange Rate, GDP Growth, Unemployment, MVA, Tourism/Remittances Dependency, Trade Openness, Policy Rate, etc.
- **Composite Stress Score (0–100):** Continuous normalized score across lenses
- **Risk Tiers:** `Low (<20)` · `Moderate (20–39)` · `Elevated (40–59)` · `High (60–79)` · `Critical (≥80)`
- **Scenario Simulation (2026–2030):** Interactive Oil Shock slider (`-50%` to `+50%`) with asymmetric transmission for Net Exporters vs. Net Importers

---

## ⚠️ Limitations & Governance Disclaimer

- **Composite Stress Score (0–100)** is an **internal illustrative proxy** inspired by IMF/World Bank surveillance tiers. It is **not** an official sovereign credit rating (S&P/Moody’s/Fitch).
- **Scenario multipliers** are illustrative linear/elasticity-based sensitivities designed for interactive stress-testing, not a full DSGE/VAR forecast.
- **Data Sources:** IMF World Economic Outlook (WEO), World Bank WDI, national official statistics.
- Some ratios (e.g., base-year exchange-rate depreciation in 2015) return `N/A` where prior-year data is unavailable.

---

## 👤 Author

**Mohamed Cherroud**  
*Macro-Financial Analyst & Data Scientist*

- 💼 [LinkedIn Profile](https://www.linkedin.com/in/mohamed-cherroud-412b582a4)
- 🐙 [GitHub Profile](https://github.com/Mohamed-Eco)
- 📍 North Africa / Global

---

> *Disclaimer: This project is developed for analytical, research, and portfolio purposes. Data sources: IMF & World Bank.*

