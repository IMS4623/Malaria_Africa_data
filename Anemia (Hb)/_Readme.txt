# Anemia (Hb) Data — African Countries (DHS STATcompiler)

##  Overview
This dataset provides information on **anemia prevalence** and **hemoglobin (Hb) levels** for **African countries**, derived from the **Demographic and Health Surveys (DHS) STATcompiler** platform.

The dataset was downloaded directly from [https://www.statcompiler.com/en/](https://www.statcompiler.com/en/), where users can select indicators, countries, and time ranges to generate custom data exports.  
The main file (`_PANEL_ALL_COUNTRIES.csv`) contains all global DHS results.  
It has been **split** into one CSV file per African country for easier analysis.

---

##  Data Source
- **Source:** [DHS Program — STATcompiler](https://www.statcompiler.com/en/)
- **Provider:** United States Agency for International Development (USAID)
- **Dataset Type:** Health and Nutrition Indicators (Population-based surveys)
- **Indicator(s):**  
  - *Anemia prevalence (%)*  
  - *Mean hemoglobin level (g/dL)*  
- **Population groups:** Women, men, and children (depending on country and survey)
- **Geographic coverage:** Global (subset: Africa)

---

##  Included Files

| File Name | Description |
|------------|-------------|
| `_PANEL_ALL_COUNTRIES.csv` | Original global DHS export file |
| `Benin.csv` | Anemia (Hb) data for Benin |
| `Burkina_Faso.csv` | Anemia (Hb) data for Burkina Faso |
| `Burundi.csv` | Anemia (Hb) data for Burundi |
| `Cameroon.csv` | Anemia (Hb) data for Cameroon |
| `Cote_d_Ivoire.csv`, `Ethiopia.csv`, `Kenya.csv`, … | One CSV file per African country |

Each per-country CSV was extracted from the original `_PANEL_ALL_COUNTRIES.csv` and cleaned to include only relevant columns.

---

##  File Structure

Each file generally includes the following columns (may vary slightly depending on export settings):

| Column | Description |
|--------|--------------|
| **Country** | Country name |
| **Survey Year** | Year when the DHS survey was conducted |
| **Indicator** | Name of the health indicator (e.g., *Anemia prevalence (%)* or *Mean hemoglobin level (g/dL)*) |
| **Sex / Age Group** | Population group measured (e.g., women 15–49, children 6–59 months) |
| **Residence Type** | Urban or rural classification |
| **Wealth Quintile** | Socioeconomic subgroup if included in export |
| **Value** | Reported percentage or mean hemoglobin value |

**Example (Burkina_Faso.csv):**
| Country | Survey Year | Indicator | Sex / Age Group | Residence Type | Value |
|----------|--------------|------------|------------------|----------------|--------|
| Burkina Faso | 2010 | Prevalence of anemia among women (%) | Women 15–49 | Total | 46.2 |
| Burkina Faso | 2010 | Mean hemoglobin (g/dL) | Women 15–49 | Total | 11.8 |
| Burkina Faso | 2015 | Prevalence of anemia among children (%) | Children 6–59 months | Total | 73.4 |

---

##  Data Processing Steps
1. **Download:** Data was downloaded directly from [DHS STATcompiler](https://www.statcompiler.com/en/) as a CSV file containing all countries (`_PANEL_ALL_COUNTRIES.csv`).  
2. **Cleaning:** Removed metadata and unused columns; standardized field names.  
3. **Splitting:** The dataset was filtered by country, and one CSV file was saved for each African nation.  
4. **Validation:** Column consistency and encoding (UTF-8) were verified for all country files.

---

##  Usage Notes
- **Unit:** Values are expressed as **percentages (%)** for prevalence indicators and **grams per deciliter (g/dL)** for hemoglobin concentration.  
- **Population coverage:** Varies by indicator (e.g., children under 5, women 15–49, etc.).  
- **Comparability:** Differences across survey years or countries may reflect changes in DHS sampling, definitions, or measurement methodology.  
- **Missing Data:** Some countries may lack recent DHS surveys or certain indicators.

---

