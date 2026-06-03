# Diabetic Patient Readmission Analysis

Exploratory data analysis, data cleaning, and predictive modeling on the UCI Diabetes 130-US Hospitals dataset to understand and predict early hospital readmission (within 30 days) among diabetic patients.

---

## Dataset

| File | Description |
|------|-------------|
| `diabetic_data.csv` | 101,766 patient encounter records with 50 features |
| `IDS_mapping.csv` | Lookup table mapping numeric IDs (admission type, discharge disposition, admission source) to human-readable labels |
| `cleaned_diabetic_data.csv` | Cleaned dataset output from Task 2, used as input for EDA and modeling |

### Target Variable

`readmitted` — whether the patient was readmitted to hospital:

- `NO` — not readmitted (54,864 records)
- `>30` — readmitted after 30 days (35,545 records)
- `<30` — readmitted within 30 days (11,357 records)

### Key Features

- **Demographics:** `race`, `gender`, `age`
- **Encounter info:** `admission_type_id`, `discharge_disposition_id`, `admission_source_id`, `time_in_hospital`
- **Clinical:** `num_lab_procedures`, `num_procedures`, `num_medications`, `number_diagnoses`, `diag_1`, `diag_2`, `diag_3`
- **Lab results:** `max_glu_serum`, `A1Cresult`
- **Medications:** 23 diabetes-related drug columns (e.g. `metformin`, `insulin`, `glipizide`)
- **Prior visits:** `number_outpatient`, `number_emergency`, `number_inpatient`

---

## Project Structure

```
├── diabetic_data.csv                  # Raw patient encounter data
├── IDS_mapping.csv                    # ID-to-label mapping reference
├── cleaned_diabetic_data.csv          # Cleaned data (output of Task 2)
├── Task1_Data_Understanding.ipynb     # Data understanding notebook
├── Task2_Data_Cleaning_ipynb.ipynb    # Data cleaning notebook
├── Task3_EDA_ipynb.ipynb              # Exploratory data analysis notebook
└── README.md
```

---

## Notebooks

### Task 1 — Data Understanding (`Task1_Data_Understanding.ipynb`)

Initial exploration of the dataset covering:

- Dataset shape and column types
- Missing value analysis (`?` placeholder detection)
- Descriptive statistics for numeric and categorical features
- Target variable (`readmitted`) distribution

### Task 2 — Data Cleaning (`Task2_Data_Cleaning_ipynb.ipynb`)

Full cleaning pipeline to produce a model-ready dataset:

- Replaced `?` placeholders with `NaN`
- Dropped columns with more than 40% missing values
- Removed duplicate rows
- Imputed missing values — median for numeric columns, mode for categorical columns
- Exported cleaned dataset as `cleaned_diabetic_data.csv`

### Task 3 — Exploratory Data Analysis (`Task3_EDA_ipynb.ipynb`)

Visual analysis of the cleaned dataset to surface patterns and relationships:

- **Univariate analysis** — distributions of readmission status, gender, age group, race, time in hospital, and number of medications
- **Bivariate analysis** — readmission rates broken down by age group and gender
- **Correlation heatmap** — relationships among 8 key numeric features (`time_in_hospital`, `num_lab_procedures`, `num_procedures`, `num_medications`, `number_outpatient`, `number_emergency`, `number_inpatient`, `number_diagnoses`)
- **Outlier detection** — boxplot analysis on `num_medications`

---

## Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Run Locally

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
jupyter notebook
```

Run the notebooks in order — Task 1 → Task 2 → Task 3. Make sure `diabetic_data.csv` and `IDS_mapping.csv` are in the same directory as the notebooks. Task 2 will generate `cleaned_diabetic_data.csv`, which Task 3 reads.

---

## Data Source

Strack, B., DeShazo, J. P., Gennings, C., et al. (2014). *Impact of HbA1c Measurement on Hospital Readmission Rates: Analysis of 70,000 Clinical Database Patient Records.* BioMed Research International.

Dataset available on the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008).
