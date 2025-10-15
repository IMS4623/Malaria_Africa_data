# Gravidity and Parity Estimates for African Countries (2000–2023)

This repository provides harmonized datasets estimating **parity** and **gravidity** for African countries using publicly available indicators from **Our World in Data (OWID)** and the **World Health Organization (WHO)**.

---

##  Overview

- **Parity** represents the *average number of live births per woman* — estimated using the **Total Fertility Rate (TFR)**.
- **Gravidity** represents the *total number of pregnancies per woman*, including live births, stillbirths, and abortions.

These estimates integrate fertility, stillbirth, and abortion data for all African countries between **2000 and 2023**.

---

##  Methodology

### 1. **Parity**
Parity ≈ **Total Fertility Rate (TFR)**  
> The average number of children born per woman over her lifetime.

**Source:**  
[Our World in Data – Children born per woman (total fertility rate)](https://ourworldindata.org/grapher/children-born-per-woman)

---

### 2. **Gravidity**
Gravidity (pregnancies per woman) was estimated using:

\[
\text{Gravidity} = \text{TFR} \times \left(1 + \frac{\text{StillbirthRate}}{1000}\right) + \frac{\text{AbortionRate}}{1000}
\]

Where:

| Variable | Definition | Source |
|-----------|-------------|--------|
| **TFR** | Children born per woman (Total Fertility Rate) | Our World in Data |
| **StillbirthRate** | Stillbirths per 1,000 total births | WHO Global Health Observatory |
| **AbortionRate** | Abortions per 1,000 women aged 15–49 | WHO SRH Abortion Rate Indicator |
| **BirthRate** | Births per 1,000 population | Our World in Data – Long-run birth rate |

---

##  Files Included

### **1. africa_gravidity_estimates_overlap_years_clean.csv**
Contains all African countries and years (2000–2023).  
Columns:
- `Country`
- `Year`
- `Birth rate`
- `StillbirthRate`
- `TFR`
- `AbortionRate`
- `Gravidity`

### **2. One CSV file per African country, containing its full time series.

---

##  Example (Angola, 2015–2019)

| Country | Year | Birth rate | StillbirthRate | TFR | AbortionRate | Gravidity |
|----------|------|-------------|----------------|-----|---------------|------------|
| Angola | 2015 | 41.8 | 19.6 | 5.77 | 33.36 | 5.92 |
| Angola | 2016 | 41.2 | 19.5 | 5.69 | 33.36 | 5.83 |
| Angola | 2017 | 40.6 | 19.5 | 5.60 | 33.36 | 5.74 |

---

##  Data Sources

| Dataset | Source / Link |
|----------|----------------|
| **Fertility (TFR)** | [Our World in Data – Children born per woman](https://ourworldindata.org/grapher/children-born-per-woman) |
| **Birth rate** | [Our World in Data – Long-run birth rate](https://ourworldindata.org/grapher/long-run-birth-rate) |
| **Stillbirth rate** | [WHO Global Health Observatory – Stillbirth rate](https://www.who.int/data/gho/data/indicators/indicator-details/GHO/stillbirth-rate-(per-1000-total-births)) |
| **Abortion rate** | [WHO SRH Abortion Rate Indicator](https://www.who.int/data/gho/data/indicators/indicator-details/GHO/srh-abortion-rate) |

---

##  Formula Recap

```text
Parity     = TFR
Gravidity  = TFR × (1 + StillbirthRate / 1000) + (AbortionRate / 1000)
