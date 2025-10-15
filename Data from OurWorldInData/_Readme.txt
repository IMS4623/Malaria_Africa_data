# Health, Demographic, and Education Indicators — African Countries (Our World in Data)

##  Overview
This dataset compiles key **population**, **health**, and **education indicators** for all **African countries**, sourced from the **Our World in Data (OWID)** platform.  
It integrates demographic, reproductive health, disease prevalence, and educational attainment metrics into a single harmonized database to support comparative and longitudinal analysis across Africa.

The global file (`_PANEL_ALL_COUNTRIES_COMBINED.csv`) was **cleaned** and **split** into separate CSV files for each African country (e.g., `Kenya.csv`, `Nigeria.csv`, etc.).

---

##  Data Source
- **Primary Source:** [Our World in Data (OWID)](https://ourworldindata.org/)
- **Publisher:** Global Change Data Lab, University of Oxford  
- **Underlying Providers:** WHO, UNICEF, World Bank, UN Population Division, UNESCO Institute for Statistics, UNAIDS, and IDF  
- **Geographic Coverage:** Global (subset: Africa)
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

---

##  Included Files

| File Name | Description |
|------------|-------------|
| `_PANEL_ALL_COUNTRIES_COMBINED.csv` | Combined dataset for all countries and indicators |
| `Algeria.csv`, `Angola.csv`, `Benin.csv`, `Botswana.csv`, … | One file per African country, filtered from the combined dataset |

Each country CSV includes all available indicators over time.

---

##  Indicators and Definitions

| Indicator Code | Indicator Description | Unit / Measurement | Source |
|----------------|-----------------------|--------------------|---------|
| **pop_age__65plus** | Population aged 65 years and older (both sexes) | Number of persons | UN Population Division |
| **pop_age__25to64** | Population aged 25–64 years (both sexes) | Number of persons | UN Population Division |
| **pop_age__15to24** | Population aged 15–24 years (both sexes) | Number of persons | UN Population Division |
| **pop_age__5to14** | Population aged 5–14 years (both sexes) | Number of persons | UN Population Division |
| **pop_age__0to4** | Population aged 0–4 years (both sexes) | Number of persons | UN Population Division |
| **female_lfp_rate** | Female labor force participation rate (ages 15+, modeled ILO estimate) | Percentage (%) | World Bank / ILO |
| **dtp3_coverage** | DTP3 immunization coverage (% of one-year-olds vaccinated) | Percentage (%) | WHO / UNICEF |
| **anemia_wra_pct** | Prevalence of anemia among women of reproductive age (15–49 years) | Percentage (%) | WHO |
| **anemia_pregnant_pct** | Prevalence of anemia among pregnant women | Percentage (%) | WHO |
| **diabetes_prevalence_pct** | Diabetes prevalence (% of adults aged 20–79 with diabetes) | Percentage (%) | IDF / WHO |
| **tfr_children_per_woman** | Total fertility rate (average number of children per woman) | Children per woman | World Bank / UN |
| **anc1_coverage_pct** | % of mothers receiving at least one antenatal care (ANC) visit during pregnancy | Percentage (%) | WHO / UNICEF |
| **anc4_coverage_pct** | % of mothers receiving at least four antenatal care (ANC) visits during pregnancy | Percentage (%) | WHO / UNICEF |
| **edu__Gross enrolment ratio in primary education** | Gross enrolment ratio in primary education (both sexes) | Percentage (%) | UNESCO |
| **edu__Gross enrolment ratio in secondary education** | Gross enrolment ratio in secondary education (both sexes) | Percentage (%) | UNESCO |
| **edu__Gross enrolment ratio in tertiary education** | Gross enrolment ratio in tertiary education (both sexes) | Percentage (%) | UNESCO |
| **edu__Completion rate, primary education (CR.1)** | Completion rate in primary education | Percentage (%) | UNESCO |
| **edu__Completion rate, lower secondary education (CR.2)** | Completion rate in lower secondary education | Percentage (%) | UNESCO |
| **hiv_prevalence_pct** | HIV prevalence among adults aged 15–49 years | Percentage (%) | UNAIDS / WHO |
| **malaria_incidence_per_1000** | Malaria incidence per 1,000 population at risk | Cases per 1,000 population | WHO Global Malaria Programme |

---

##  Example (Kenya.csv)

| Country | Year | Indicator | Value | Source |
|----------|------|------------|--------|---------|
| Kenya | 2000 | Population aged 0–4 | 4,390,000 | UN DESA |
| Kenya | 2000 | DTP3 immunization coverage (% of one-year-olds vaccinated) | 72 | WHO / UNICEF |
| Kenya | 2005 | Prevalence of anemia among women of reproductive age (%) | 35.4 | WHO |
| Kenya | 2010 | Gross enrolment ratio in primary education (%) | 107.2 | UNESCO |
| Kenya | 2015 | HIV prevalence among adults aged 15–49 years (%) | 5.4 | UNAIDS |
| Kenya | 2019 | Malaria incidence per 1,000 population | 58 | WHO |

---

##  Data Processing Steps

1. **Download:**  
   The combined dataset was exported from Our World in Data, including all indicators and global coverage.

2. **Cleaning:**  
   - Removed unused metadata and non-country rows.  
   - Standardized indicator labels and column names.  
   - Ensured consistent units and year formatting.

3. **Splitting:**  
   - Filtered the dataset by country.  
   - Generated one CSV per African country (e.g., `Kenya.csv`, `South_Africa.csv`, etc.).

4. **Validation:**  
   - Checked value ranges and missing entries.  
   - Verified alignment with OWID metadata definitions.

---


###  Data Gaps and Limitations
- **Incomplete time series:**  
  Many indicators (especially health-related ones like *anemia prevalence*, *ANC coverage*, and *malaria incidence*) are not available annually. Data may appear intermittently (e.g., every 5 years) due to survey-based collection.
  
- **Variable start years:**  
  Some countries have data starting as early as the 1980s (for population) while others only begin around 2000 (for health or education indicators).
  
- **Indicator coverage variation:**  
  Not all countries report every indicator. For example:
  - *ANC1/ANC4 coverage* may be missing for smaller nations or conflict-affected areas.
  - *Education completion rates* are sometimes only available for select years.
  - *Malaria incidence* is not relevant or reported for non-endemic countries.

- **Source inconsistencies:**  
  OWID harmonizes multiple data providers. Minor differences from official WHO/UNICEF dashboards can occur due to version updates or modeling revisions.

- **Data rounding and estimation:**  
  Most values are rounded or modeled at national level; raw microdata are not included.

###  General Notes
- Units are standardized across countries (percentages, cases per 1,000, or population counts).  
- Fertility, education, and population data are typically modeled estimates rather than direct survey counts.  
- Use caution when performing inter-country comparisons—consider each indicator’s data source and update frequency.

---

##  Citation

When using this dataset, please cite:

> Our World in Data (OWID). *Global Dataset on Health, Demographic, and Education Indicators.*  
> Compiled from WHO, UNICEF, UNESCO, UNAIDS, IDF, ILO, and UN Population Division sources.  
> Available at: [https://ourworldindata.org/](https://ourworldindata.org/)  
