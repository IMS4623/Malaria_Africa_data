# DHS Malaria Treatment Indicators (Africa)

This repository contains data extracted from Demographic and Health Surveys (DHS) for African countries.  
It summarizes malaria treatment indicators for children under age 5 who had fever in the two weeks preceding the survey.

---

##  Data Overview

Two CSV files are included:

### 1. `malaria_treatment_summary.csv`
Summary indicators by country and survey year.

| Column | Description |
|---------|-------------|
| `file` | DHS source file name (e.g., `NGKR7AFL.DTA`) |
| `country` | Country name (derived from DHS file code) |
| `survey_year` | Year of survey fieldwork |
| `n_fever_u5` | Number of children under five with fever in the past two weeks (sample count) |
| `pct_any_antimalarial` | Weighted percentage of those children who received **any antimalarial drug** |
| `pct_act` | Weighted percentage who received an **ACT (Artemisinin-based Combination Therapy)** |

**Interpretation example:**
> `pct_any_antimalarial = 56.7` means that 56.7% of children under 5 with fever received any antimalarial treatment in that survey.

---

### 2. `malaria_treatment_type_breakdown.csv`
Breakdown of treatment types among children with fever (weighted percentages).

| Column | Description |
|---------|-------------|
| `file` | DHS source file name |
| `country` | Country name |
| `survey_year` | Year of survey |
| `type_code` | Variable code (e.g., `h32d` or numeric category from `hml13`) |
| `type_label` | Drug type or treatment category (e.g., *ACT*, *SP/Fansidar*, *Quinine*, *Other*) |
| `pct_of_fever_u5` | Weighted percentage of fever cases under 5 receiving this specific drug type |



---

##  Methodology

- **Population:** Children under five years old who had fever in the last two weeks (`h22 == 1`).
- **Data Sources:** DHS Program microdata (Children’s Recode `KR` and Household Member Recode `PR` files).
- **Weighting:** Sampling weights applied (`v005` for KR, `hv005` for PR), divided by 1,000,000.
- **Variables used:**
  - KR files → `h32a–h32z` (drug types)
  - PR files → `hml12`, `hml13`, `hml18`
- **Indicators:**
  - *Any antimalarial* = any drug variable == 1  
  - *ACT* = any ACT-type variable == 1 (`h32d`, `h32e`, `h32q`, `h32r`, or `hml18 == 1`)

---

