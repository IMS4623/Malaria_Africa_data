# Abortion Data — African Countries (WHO Global Health Observatory)

##  Overview
This dataset contains national data on **abortion rates** (per 1,000 women aged 15–49 years) for countries across **Africa**, sourced directly from the **World Health Organization (WHO) Global Health Observatory (GHO)**.

The data were downloaded from the WHO indicator page:
> **Indicator:** *Abortion rate (per 1,000 women aged 15–49 years)*  
> [https://www.who.int/data/gho/data/indicators/indicator-details/GHO/SRH_ABORTION_RATE](https://www.who.int/data/gho/data/indicators/indicator-details/GHO/SRH_ABORTION_RATE)

The main file (`_PANEL_ALL_COUNTRIES.csv`) includes all global observations.  
It has been **cleaned** and **split** into separate CSV files for each African country.

---

##  Data Source
- **Source:** [WHO Global Health Observatory (GHO)](https://www.who.int/data/gho)
- **Indicator name:** *Abortion rate (per 1,000 women aged 15–49 years)*
- **Indicator code:** `SRH_ABORTION_RATE`
- **Publisher:** World Health Organization (WHO)
- **Unit:** Abortions per 1,000 women aged 15–49 years
- **Update frequency:** Periodic (based on WHO global reproductive health estimates)
- **Geographic coverage:** Global (subset: Africa)

---

##  Included Files

| File Name | Description |
|------------|-------------|
| `_PANEL_ALL_COUNTRIES.csv` | WHO GHO dataset covering all global observations |
| `Angola.csv` | Abortion rate data for Angola |
| `Benin.csv` | Abortion rate data for Benin |
| `Botswana.csv` | Abortion rate data for Botswana |
| `Burkina_Faso.csv` | Abortion rate data for Burkina Faso |
| `Cameroon.csv`, `Ethiopia.csv`, `Nigeria.csv`, `South_Africa.csv`, … | One CSV file per African country |

Each per-country file contains only that nation’s data, filtered and formatted for consistency.

---

##  File Structure

Each country file follows the standardized schema below:

| Column | Description |
|--------|--------------|
| **Country** | Country name (standardized to WHO GHO naming convention) |
| **Year** | Year of the estimate |
| **Indicator** | Indicator name — “Abortion rate (per 1,000 women aged 15–49 years)” |
| **Value** | Estimated abortion rate |
| **Source** | World Health Organization (WHO GHO) |

**Example (Botswana.csv):**

| Country | Year | Indicator | Value | Source |
|----------|------|------------|--------|---------|
| Botswana | 2000 | Abortion rate (per 1,000 women aged 15–49 years) | 22.5 | WHO |
| Botswana | 2005 | Abortion rate (per 1,000 women aged 15–49 years) | 24.1 | WHO |
| Botswana | 2010 | Abortion rate (per 1,000 women aged 15–49 years) | 25.8 | WHO |

---

##  Data Processing Steps
1. **Download:**  
   The dataset was downloaded directly from the WHO GHO portal in CSV format (`_PANEL_ALL_COUNTRIES.csv`).

2. **Cleaning:**  
   - Retained only relevant fields: *Country, Year, Indicator, Value, Source*  
   - Removed extra metadata columns (e.g., Region, IndicatorCode, ValueTypeName)  
   - Standardized country names and ensured consistent units (per 1,000 women aged 15–49)

3. **Splitting:**  
   - The global file was filtered by country.  
   - Separate CSVs were generated for each African nation.

4. **Verification:**  
   - Confirmed year coverage and data completeness per country.  
   - Verified encoding (UTF-8) for compatibility.

---

##  Usage Notes
- **Indicator meaning:**  
  The abortion rate measures the **number of abortions per 1,000 women aged 15–49 years** in a given year.  
  Estimates are derived from national reports, surveys, and statistical models by WHO and partners.
- **Coverage:**  
  Not all countries report annually; missing years indicate unavailable data or modeled estimates.
- **Comparability:**  
  Rates may vary across years and countries due to differences in reporting completeness and estimation methodology.

---

##  Citation

When using this dataset, please cite:

> World Health Organization (WHO). *Global Health Observatory (GHO) data — Abortion rate (per 1,000 women aged 15–49 years).*  
> Available at: [https://www.who.int/data/gho/data/indicators/indicator-details/GHO/SRH_ABORTION_RATE](https://www.who.int/data/gho/data/indicators/indicator-details/GHO/SRH_ABORTION_RATE)

---
