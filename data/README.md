# Data

## Heart Failure Clinical Records Dataset

| Property | Value |
|----------|-------|
| **Source** | [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Heart+failure+clinical+records) |
| **Records** | 299 patients |
| **Features** | 12 clinical features + 1 target |
| **Target** | `DEATH_EVENT` (0 = survived, 1 = died) |
| **Missing values** | None |
| **Class distribution** | 203 survived, 96 died (32.1% positive rate) |

## Features

| Feature | Type | Description |
|---------|------|-------------|
| age | Continuous | Age in years |
| anaemia | Binary | Decrease of red blood cells (0/1) |
| creatinine_phosphokinase | Continuous | Level of CPK enzyme in blood (mcg/L) |
| diabetes | Binary | Whether patient has diabetes (0/1) |
| ejection_fraction | Continuous | Percentage of blood leaving the heart per contraction |
| high_blood_pressure | Binary | Whether patient has hypertension (0/1) |
| platelets | Continuous | Platelet count in blood (kiloplatelets/mL) |
| serum_creatinine | Continuous | Level of serum creatinine in blood (mg/dL) |
| serum_sodium | Continuous | Level of serum sodium in blood (mEq/L) |
| sex | Binary | Sex of patient (0 = female, 1 = male) |
| smoking | Binary | Whether patient smokes (0/1) |
| time | Continuous | Follow-up period in days |
| DEATH_EVENT | Binary | Target — whether patient died during follow-up (0/1) |

## Citation

Chicco, D., Jurman, G. Machine learning can predict survival of patients with heart failure from serum creatinine and ejection fraction alone. *BMC Med Inform Decis Mak* 20, 16 (2020).
