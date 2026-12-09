#  Healthcare Patient & Billing Exploratory Data Analysis (EDA)

A comprehensive end-to-end Exploratory Data Analysis (EDA) project analyzing **55,500 patient admission records** (`healthcare_dataset.csv`) using Python. This project uncovers demographic distributions, medical condition prevalence, hospital stay durations, diagnostic test outcomes, and billing dynamics across multi-payer insurance providers.

---

## Table of Contents
- [Project Overview & Problem Statement](#-project-overview--problem-statement)
- [Domain Context](#-domain-context)
- [Dataset Description](#-dataset-description)
- [Tech Stack & Libraries](#-tech-stack--libraries)
- [Project Workflow](#-project-workflow)
- [Key Insights & Findings](#-key-insights--findings)
- [Anomalies & Data Quality Observations](#-anomalies--data-quality-observations)
- [Actionable Recommendations](#-actionable-recommendations)
- [Repository Structure](#-repository-structure)
- [How to Run Locally](#-how-to-run-locally)

---

##  Project Overview & Problem Statement

Healthcare institutions generate massive volumes of patient, clinical, and financial data daily through admissions, diagnostic testing, medication prescriptions, and insurance billing. Fluctuating patient volumes, varying lengths of stay, and wide disparities in treatment charges create operational and financial challenges for hospital administrators.

**Objective:**  
Clean, pre-process, analyze, and visualize **55,500 hospital admission records** to identify:
1. Demographic and condition-wise disease prevalence across age groups and genders.
2. Length-of-stay patterns across admission types (`Emergency`, `Urgent`, `Elective`).
3. Key drivers behind treatment billing amounts and daily hospital costs.
4. Diagnostic test outcome trends (`Normal`, `Abnormal`, `Inconclusive`) and multi-payer insurance revenue shares.

---

##  Domain Context

The healthcare industry relies on coordinated clinical, operational, and financial workflows:
* **Clinical Management:** Tracking chronic and acute illnesses, prescribed medications, and diagnostic lab outcomes.
* **Hospital Operations:** Managing bed capacity, room allocations, admission urgency, and inpatient length of stay.
* **Financial & Insurance Administration:** Reconciling treatment charges, post-discharge adjustments, and claims across major insurance carriers.

---

## Dataset Description

* **File Name:** `healthcare_dataset.csv`
* **Raw Dimensions:** 55,500 rows × 15 columns
* **Cleaned Dimensions:** 54,966 unique rows (54,860 standard positive-billing records after separating 106 refund/adjustment rows)

### Feature Dictionary

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `Name` | `object` (Text) | Full name of the admitted patient |
| `Age` | `int64` (Numeric) | Age of the patient at admission (13 to 89 years) |
| `Gender` | `object` (Categorical) | Biological gender (`Male`, `Female`) |
| `Blood Type` | `object` (Categorical) | Patient blood group (`A+`, `A-`, `B+`, `B-`, `O+`, `O-`, `AB+`, `AB-`) |
| `Medical Condition` | `object` (Categorical) | Primary diagnosis (`Arthritis`, `Asthma`, `Cancer`, `Diabetes`, `Hypertension`, `Obesity`) |
| `Date of Admission` | `datetime64` | Date the patient was admitted to the hospital (2019–2024) |
| `Doctor` | `object` (Text) | Attending physician assigned to the patient |
| `Hospital` | `object` (Text) | Healthcare facility where treatment was provided |
| `Insurance Provider` | `object` (Categorical) | Health insurer covering the claim (`Aetna`, `Blue Cross`, `Cigna`, `Medicare`, `UnitedHealthcare`) |
| `Billing Amount` | `float64` (Numeric) | Total billed cost of treatment and hospital stay (USD) |
| `Room Number` | `int64` (Numeric) | Assigned hospital room number (101 to 500) |
| `Admission Type` | `object` (Categorical) | Nature of admission (`Elective`, `Emergency`, `Urgent`) |
| `Discharge Date` | `datetime64` | Date the patient was discharged from the hospital |
| `Medication` | `object` (Categorical) | Primary medication prescribed (`Aspirin`, `Ibuprofen`, `Lipitor`, `Paracetamol`, `Penicillin`) |
| `Test Results` | `object` (Categorical) | Outcome of diagnostic tests (`Abnormal`, `Inconclusive`, `Normal`) |

---

## Tech Stack & Libraries

* **Language:** Python 3.x
* **Environment:** JupyterLab / Jupyter Notebook
* **Data Manipulation & Analysis:** `Pandas`, `NumPy`
* **Data Visualization:** `Matplotlib`, `Seaborn`

---

## Project Workflow

### 1. Data Loading & Initial Inspection
* Inspected dataset shape (`55,500 × 15`), column data types, non-null counts, and summary statistics (`describe()`).
* Identified date columns stored as strings, mixed-case capitalization in `Name`, duplicate rows, and negative billing values.

### 2. Data Pre-Processing & Feature Engineering
* **Missing Values:** Verified `0` missing/null values across all 15 columns.
* **Deduplication:** Removed **534 exact duplicate rows**, retaining **54,966 unique records**.
* **Text Standardization:** Converted `Name` to clean Title Case (`.str.title().str.strip()`).
* **Type Conversion:** Converted `Date of Admission` and `Discharge Date` to `datetime64`.
* **Billing Anomaly Handling:** Flagged **106 records** with negative `Billing Amount` values (`< $0`) as post-discharge refunds/adjustments (`Is_Refund_Or_Adjustment`) and isolated positive charges (`df_clean`) for cost analysis.
* **Engineered Features:**
  * `Length of Stay`: `(Discharge Date - Date of Admission).dt.days` (1 to 30 days)
  * `Admission Year` & `Admission Month`: Extracted from `Date of Admission` for temporal trend analysis
  * `Age Group`: Binned into `Child/Teen (13–18)`, `Young Adult (19–35)`, `Middle-Aged (36–50)`, `Senior (51–65)`, and `Elderly (66+)`
  * `Cost Per Day`: `Billing Amount / Length of Stay`

### 3. Exploratory Data Analysis (EDA)
* **Univariate Analysis:** Evaluated distributions, skewness, and frequency breakdowns across age, billing amounts, length of stay, medical conditions, admission types, and test results.
* **Bivariate Analysis:** Built `groupby()` aggregations comparing medical conditions, insurance providers, admission types, and yearly trends against billing and stay duration.
* **Multivariate Analysis:** Generated pivot tables (`Medical Condition × Admission Type` billing, `Age Group × Medical Condition` stay length), cross-tabulations (`Medical Condition × Test Results`), and a Pearson correlation matrix.

### 4. Data Visualizations (12 Charts)
1. **Histogram + KDE:** Distribution of Patient Age with mean reference line
2. **Box Plot:** Spread and quartiles of Billing Amount ($)
3. **Bar Chart:** Patient Count by Medical Condition
4. **Donut Chart:** Share of Admissions by Admission Type
5. **Grouped Bar Chart:** Medical Condition breakdown by Gender
6. **Box Plot:** Billing Amount distribution across Medical Conditions
7. **Horizontal Bar Chart:** Total Billed Revenue ($ Millions) by Insurance Provider
8. **Line Chart:** Monthly Patient Admission Trends (2019–2024)
9. **Violin Plot:** Length of Stay distribution by Admission Type
10. **Correlation Heatmap:** Relationships among numerical features (`Age`, `Billing Amount`, `Room Number`, `Length of Stay`, `Cost Per Day`)
11. **Pivot Table Heatmap:** Mean Billing Amount by Medical Condition and Admission Type
12. **Scatter Plot:** Cost Per Day vs. Length of Stay colored by Diagnostic Test Results

---

##  Key Insights & Findings

1. **Uniform Disease Burden Across Conditions:** All six tracked medical conditions (*Arthritis, Diabetes, Hypertension, Obesity, Cancer,* and *Asthma*) occur at nearly identical frequencies (~9,100–9,200 cases each, or **~16.6%** per condition), indicating balanced baseline demand across departments.
2. **Balanced Gender and Age Distribution:** Patient admissions are evenly split between **Male (50.04%)** and **Female (49.96%)** patients across ages 13 to 89 (mean age **51.5 years**), with no gender skew across conditions or admission urgency.
3. **Flat-Rate / Procedural Billing Structure:** Mean billing remains consistent at ** ~  25,540 ** regardless of medical condition, patient age, or length of stay  (r  ≈  0.00  correlation between Length of Stay and Billing Amount). Consequently, shorter stays incur a dramatically higher **Cost Per Day** (up to $50,000+/day for 1-day stays vs. ~ 850/day for 30-day stays).
4. **High Proportion of Abnormal and Inconclusive Diagnostic Tests:** Roughly two-thirds of diagnostic test results return as **Abnormal (~33.6%)** or **Inconclusive (~33.1%)**, with only **~33.3% Normal**—signaling potential diagnostic bottlenecks and repeat testing overhead.
5. **Even Multi-Payer Insurance Distribution:** Total billed revenue is distributed evenly (~20% each, **~$280M** per insurer) across *Cigna, Medicare, UnitedHealthcare, Blue Cross,* and *Aetna*.

---

##  Anomalies & Data Quality Observations

* **Duplicate Entries:** 534 exact duplicate records existed in the raw file and were removed to prevent inflated patient and revenue totals.
* **Negative Billing Amounts:** 106 rows contained negative billing figures (down to `-$2,008.49`), representing post-discharge adjustments, write-offs, or refunds.
* **Inconsistent Name Casing:** Patient names contained erratic mixed-case characters (e.g., `DaNnY sMitH`), requiring text normalization prior to grouping.

---

##  Actionable Recommendations

1. **Separate Refunds & Adjustments from Gross Revenue:** Configure hospital billing systems to tag negative charges under a dedicated `Adjustment/Refund` transaction type rather than mixing them into gross billing totals.
2. **Audit High Inconclusive Lab Test Rates:** Review sample collection and lab calibration workflows to reduce the **33.1%** inconclusive diagnostic rate, lowering repeat test costs and speeding up discharge decisions.
3. **Benchmark Short-Stay Per-Day Costs:** Implement itemized procedural billing reviews for short inpatient stays (1–3 days) where daily charges spike significantly.
4. **Maintain Balanced Departmental & Payer Operations:** Allocate baseline staffing, bed capacity, and medication inventory evenly across the six core medical conditions while maintaining standardized claim-reconciliation workflows across all five insurance providers.
5. **Enforce EHR Front-End Data Validation:** Add unique admission IDs, automated title-case formatting, and duplicate-entry alerts in Electronic Health Record (EHR) forms.

---
