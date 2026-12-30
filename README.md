# Smoking and Health Analysis Dashboard

**Student:** R. Yasar Arafath | **Tool used:** Microsoft Power BI

## 1. Project overview
Exploratory Power BI report prepared for Ricky to present smoking habits, organ-wise conditions, cholesterol, blood pressure risk, and estimated smoking exposure across 10,000 patients. Educational and exploratory analysis only — does not establish medical diagnoses or prove causation.

## 2. Dataset
`Smoking_Health_Analysis.csv` (10,000 rows, 15 columns, `PT00001`–`PT10000`, `Diagnosis_Date` from `2021-01-01` to `2026-09-30`; 2026 is partial with 1,293 rows).

## 3. Data preparation
- 0 missing values and 0 exact duplicates.
- Kept all rows intact and flagged 49 BP anomalies (`Diastolic_BP_mmHg >= Systolic_BP_mmHg`, up to 20 mmHg diff).
- Separated `Former Smoker` (2,722 rows, `Cigarettes_Per_Day = 0`, avg `16.18` years smoking) into `Former (N/A)` for pack-year exposure.
- Noted overlap: 2,692 patients have a recorded organ with `No Diagnosed Condition`, while 1,237 have `No Recorded Organ Condition` with systemic conditions (`Hypertension` 494, `High Cholesterol` 476, `Type 2 Diabetes` 267).

## 4. KPI definitions (DAX measures)
- Total Patients: `10,000` | Current Smokers: `3,015` (`30.15%`) | Recorded Organ: `7,227` (`72.27%`) | Recorded Condition: `5,772` (`57.72%`).
- Avg Cigarettes (Current Smokers): `17.11` (all rows: `5.16`) | Avg Cholesterol: `196.9 mg/dL` | Avg Systolic BP: `123.2 mmHg`.
- BP Risk: `Lower Range` (`<120` & `<80`, 2,500), `Elevated` (`120–129` & `<80`, 1,451), `High` (`>=130` or `>=80`, 6,049).

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
- Smoking status: `Never Smoked` 4,263 (42.6%), `Current Smoker` 3,015 (30.2%), `Former Smoker` 2,722 (27.2%).
- Organs with recorded conditions: `Lungs` 1,956/2,792 (70.1%, led by COPD 717), `Liver` 769/1,231 (62.5%), `Kidneys` 592/1,007 (58.8%), `Heart` 1,218/2,197 (55.4%, led by CAD 530).
- Cholesterol by BP Risk: `Lower Range` 195.4, `Elevated` 195.7, `High` 197.8 mg/dL (`64.9%` of current smokers are in `High`).
- Age & exposure: `60+` has the most current smokers (1,124; 37.3% of smokers); `45-59` has the highest within-group rate (31.4%). Avg systolic BP rises from `122.0` (`Never Smoked`) to `128.9` (`Very Heavy 40+ PY`), while condition rates stay `52.3%–59.0%`.

## 7. Recommendations
- Prioritize screening and follow-up for `45-59` and `60+` smokers.
- Track continuous vitals (`Total_Cholesterol_mg_dL`, `Systolic_BP_mmHg`, `Resting_Heart_Rate_bpm`) alongside diagnosis counts.
- Add intake validation to prevent `Diastolic >= Systolic` entries and capture historical daily cigarettes for former smokers.

## 8. How to use the dashboard
Open `dashboard/Smoking_and_Health_Analysis_Dashboard.pbix` in Power BI Desktop, apply `dashboard/smoking_health_theme.json`, verify DAX from `dashboard/smoking_health_dax.dax`, and filter using Gender, Region, Age Group, Smoking Status, and BP Risk Category.

## 9. Limitations
Exploratory dataset only; former smokers lack daily cigarette counts; 49 BP anomaly rows exist; 2026 data ends September 30, 2026.
