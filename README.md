# 🏥 Hospital Patient & Healthcare Analytics

An end-to-end exploratory data analysis (EDA) of hospital admissions data — patient volume trends, department-level readmission risk, length of stay, cost, and satisfaction.

![Python](https://img.shields.io/badge/Python-3.12-blue)
![pandas](https://img.shields.io/badge/pandas-2.x-150458)
![status](https://img.shields.io/badge/status-complete-brightgreen)
![license](https://img.shields.io/badge/license-MIT-lightgrey)

---

## 📌 Project Overview

This project analyzes **5,000 patient admissions** across 2023-2024, spanning 7 hospital departments, 3 admission types, and 4 insurance categories. The goal is to answer questions a hospital operations or quality-improvement team would actually ask:

- How does patient volume vary month to month, and when should staffing/bed capacity scale up?
- Which departments have the highest 30-day readmission rates?
- How do length of stay and cost vary by department and admission type?
- Is there a relationship between patient satisfaction and readmission?
- What does the patient population look like by age group and insurance type?

## 🗂️ Repository Structure

```
hospital-patient-analytics/
├── data/
│   └── hospital_admissions.csv       # Raw dataset (5,000 admissions, synthetic but realistic)
├── notebooks/
│   └── hospital_patient_analytics.ipynb   # Full analysis notebook (run this)
├── src/
│   ├── generate_data.py              # Script that generated the synthetic dataset
│   └── analysis.py                   # Standalone script that reproduces all charts
├── images/                           # Exported chart images (used below)
├── requirements.txt
├── LICENSE
└── README.md
```

## 📊 Dataset

| Column | Description |
|---|---|
| `patient_id` | Unique patient/admission identifier |
| `admission_date`, `discharge_date` | Admission and discharge dates |
| `department` | Cardiology / Orthopedics / General Medicine / Pediatrics / Oncology / Neurology / Emergency |
| `admission_type` | Emergency / Elective / Urgent |
| `age`, `gender` | Patient demographics |
| `insurance_type` | Private / Medicare / Medicaid / Uninsured |
| `length_of_stay` | Days spent admitted |
| `total_cost` | Total billed cost for the admission |
| `readmitted_30_days` | Whether the patient was readmitted within 30 days |
| `satisfaction_score` | Patient satisfaction rating (1-5) |

The dataset is synthetic (generated via `src/generate_data.py`) but intentionally includes realistic messiness — duplicate rows and missing values — to demonstrate a proper cleaning workflow, plus built-in seasonality, department-level risk, and cost patterns so the insights below reflect genuine, discoverable signal rather than noise.

## 🔧 Tools & Libraries

- **Python** (pandas, NumPy) — data cleaning & aggregation
- **Matplotlib / Seaborn** — visualization
- **Jupyter Notebook** — analysis narrative

## 🚀 How to Run

```bash
git clone https://github.com/<your-username>/hospital-patient-analytics.git
cd hospital-patient-analytics
pip install -r requirements.txt

# (optional) regenerate the dataset from scratch
python src/generate_data.py

# reproduce all charts as PNGs in images/
python src/analysis.py

# or explore interactively
jupyter notebook notebooks/hospital_patient_analytics.ipynb
```

## 📈 Key Visualizations

**Monthly admissions volume** — clear winter-season spike (Dec-Feb), consistent with flu-season demand.

![Monthly Admissions](images/01_monthly_admissions.png)

**30-day readmission rate by department** — Oncology leads, followed by Cardiology and Neurology.

![Readmission by Department](images/02_readmission_by_department.png)

**Average length of stay by department** — Oncology patients stay longest on average.

![LOS by Department](images/03_los_by_department.png)

**Admissions by department & age group** (heatmap)

![Admissions Heatmap](images/04_admissions_heatmap.png)

**Cost distribution by admission type** — Emergency admissions show wider cost variance than Elective.

![Cost by Admission Type](images/05_cost_by_admission_type.png)

**Patient mix by insurance type**

![Insurance Mix](images/06_insurance_mix.png)

**Satisfaction score vs. 30-day readmission** — readmitted patients report lower satisfaction.

![Satisfaction vs Readmission](images/07_satisfaction_vs_readmission.png)

## 🔍 Key Findings

- Overall 30-day readmission rate is **~13%**, with **Oncology** the highest at ~23%, followed by Cardiology and Neurology.
- **Oncology** also has the longest average length of stay and highest average cost per admission, consistent with its clinical complexity.
- Admissions are **seasonal**, peaking in winter months (Dec-Feb) — likely tied to flu season and related complications.
- **Emergency** admissions show wider cost variance than **Elective** admissions, reflecting less predictable resource needs.
- Patients readmitted within 30 days report **meaningfully lower satisfaction scores**, suggesting a link between care/discharge experience and readmission risk.

## 💡 Recommendations

1. Prioritize discharge-planning and follow-up care investment in Oncology, Cardiology, and Neurology to reduce readmissions.
2. Scale staffing and bed capacity ahead of winter months based on the observed seasonal admissions pattern.
3. Investigate the satisfaction-readmission link further (e.g., discharge surveys) to identify actionable service gaps.
4. Build a readmission risk model (e.g., logistic regression) using age, department, admission type, and length of stay as features to flag high-risk patients before discharge.

## 🧠 Skills Demonstrated

`Data Cleaning` · `Exploratory Data Analysis` · `Data Aggregation & Grouping` · `Data Visualization` · `Time Series Trends` · `Healthcare Analytics` · `Python (pandas, matplotlib, seaborn)`

## ⚠️ Disclaimer

This project uses a **fully synthetic dataset** generated for portfolio/educational purposes. It does not contain real patient data and is not intended for clinical or research use.

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

*If you found this useful, consider ⭐ starring the repo!*
