# Adverse Pregnancy Outcomes — African Countries (Stillbirth, Preterm Birth, Low Birth Weight)

##  Overview
This dataset compiles **adverse pregnancy outcome indicators** for all **African countries**, including:
- **Stillbirth rate** (per 1,000 total births)  
- **Preterm birth rate** (per 100 live births)  
- **Low birth weight (LBW) rate** (% of live births < 2,500 g)

Data were obtained from official **UNICEF** and **WHO** global databases and cleaned to include only African countries.  
Each indicator was downloaded separately, merged, and split into **individual country CSV files** for easier access and analysis.

---

##  Data Sources

| Indicator | Source | Publisher | Access Link |
|------------|---------|------------|--------------|
| **Stillbirth rate** | UNICEF — *Child Survival: Stillbirths* | UNICEF | [https://data.unicef.org/topic/child-survival/stillbirths/](https://data.unicef.org/topic/child-survival/stillbirths/) |
| **Low birth weight (LBW)** | UNICEF / WHO Joint Dataset | UNICEF & WHO | [https://data.unicef.org/resources/dataset/low-birthweight-data/](https://data.unicef.org/resources/dataset/low-birthweight-data/) |
| **Preterm birth rate** | WHO Global Health Observatory (GHO) | WHO | [https://www.who.int/data/gho/data/indicators/indicator-details/GHO/preterm-birth-rate-per-100-live-births](https://www.who.int/data/gho/data/indicators/indicator-details/GHO/preterm-birth-rate-per-100-live-births) |

Each dataset was downloaded in its original format (`.xlsx` or `.csv`) and then cleaned for consistency in naming, units, and country coverage.

---

##  Included Files

| File Name | Description |
|------------|-------------|
| `_Stillbirth-rate-and-deaths_2024-Africa.xlsx` | Raw UNICEF stillbirth rate data (Africa only) |
| `_UNICEF-WHO-LBW-estimates-2023-Africa.xlsx` | Raw UNICEF–WHO low birth weight estimates |
| `_preterm_birth_clean.csv` | Cleaned WHO preterm birth rate data |
| `Algeria.csv`, `Angola.csv`, `Benin.csv`, … | Per-country CSV files combining all three indicators |

Each per-country file (e.g., `Kenya.csv`, `Nigeria.csv`) includes the final cleaned data for that country.

---

##  File Structure

Each country CSV has the following standardized columns:

| Column | Description |
|--------|--------------|
| **Country** | Country name (standardized to UN/WHO naming) |
| **Year** | Year of data observation or estimate |
| **Indicator** | One of: *Stillbirth rate (per 1,000 total births)*, *Preterm birth rate (per 100 live births)*, *Low birth weight (%)* |
| **Value** | Reported or estimated numerical value |
| **Source** | Data provider (UNICEF or WHO) |

**Example (Benin.csv):**

| Country | Year | Indicator | Value | Source |
|----------|------|------------|--------|---------|
| Benin | 2015 | Stillbirth rate (per 1,000 total births) | 22 | UNICEF |
| Benin | 2020 | Preterm birth rate (per 100 live births) | 10.8 | WHO |
| Benin | 2020 | Low birth weight (%) | 14.6 | UNICEF–WHO |

---

##  Data Processing Steps

1. **Download**
   - Three official datasets were downloaded from the UNICEF and WHO websites.  
   - Files:  
     `_Stillbirth-rate-and-deaths_2024-Africa.xlsx`,  
     `_UNICEF-WHO-LBW-estimates-2023-Africa.xlsx`,  
     `_preterm_birth_clean.csv`

2. **Cleaning**
   - Retained only relevant columns: *Country, Year, Indicator, Value, Source*  
   - Standardized country names and units  
   - Removed missing or duplicate entries  

3. **Merging**
   - Combined all three indicators by country and year.  
   - Verified consistency across sources and harmonized indicator labels.  

4. **Splitting**
   - Generated one CSV per African country (e.g., `Kenya.csv`, `South_Africa.csv`).  
   - Ensured UTF-8 encoding for compatibility.

---

##  Usage Notes
- **Units:**
  - Stillbirth rate → per 1,000 total births  
  - Preterm birth rate → per 100 live births  
  - Low birth weight → percentage (%) of live births under 2,500 g  
- Data represent the **most recent national estimates** published by UNICEF and WHO.  
- Missing years indicate lack of reported or modeled data.  
- Differences between sources reflect variations in estimation methods and reporting periods.

---

##  Citation

When using this dataset, please cite as follows:

> UNICEF and WHO. *Adverse Pregnancy Outcomes Data: Stillbirths, Preterm Birth, and Low Birth Weight (Africa subset)*.  
> Retrieved from:  
> - UNICEF. *Child Survival: Stillbirths.* [https://data.unicef.org/topic/child-survival/stillbirths/](https://data.unicef.org/topic/child-survival/stillbirths/)  
> - UNICEF & WHO. *Low Birthweight Data.* [https://data.unicef.org/resources/dataset/low-birthweight-data/](https://data.unicef.org/resources/dataset/low-birthweight-data/)  
> - WHO. *Preterm Birth Rate (per 100 live births).* [https://www.who.int/data/gho/data/indicators/indicator-details/GHO/preterm-birth-rate-per-100-live-births](https://www.who.int/data/gho/data/indicators/indicator-details/GHO/preterm-birth-rate-per-100-live-births)

---