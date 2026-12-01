# Hyderabad Community Clinics — Patient Segmentation

Reproducible patient-level segmentation project for a fictional four-hospital network. It cleans event records, engineers behavioural features, compares RFM-style scoring with K-means, profiles segments, and evaluates period-to-period stability.

> **Important:** No real hospital data was supplied with this project. The repository contains a runnable pipeline, not fabricated clinical conclusions. Add approved, anonymised data locally; never commit patient-level data or identifiers to GitHub.

## 1. Expected input files

Place these CSVs in `data/` (the folder is intentionally empty in Git):

| File | Required columns | Useful optional columns |
|---|---|---|
| `opd.csv` | `patient_id`, `visit_date` | `hospital_id`, `department`, `diagnosis`, `dob` or `age` |
| `admissions.csv` | `patient_id`, `admission_date`, `discharge_date` | `hospital_id`, `diagnosis` |
| `labs.csv` | `patient_id`, `test_date` | `hospital_id`, `test_name`, `diagnosis` |
| `billing.csv` | `patient_id`, `bill_date`, `amount` | `hospital_id`, `gst_amount` |

Patient identifiers may alternatively be named `UHID` or `MRN`. Event dates can be named `date`. Date parsing uses day-first format; confirm this matches your source exports.

## 2. Setup

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
# macOS/Linux:
source .venv/bin/activate
pip install -r requirements.txt
```

Run:

```bash
python src/segmentation.py --data data --config config.json --out outputs
```

## 3. Data quality decisions

- Exact duplicate rows are removed within each source file.
- Diagnosis free text is normalized into broad keyword-based groups. This is a transparent baseline, not a validated medical coding system; have a clinician/data steward review mappings and unknowns.
- Age is derived from DOB where available; otherwise numeric age is retained. DOB is not written to output features.
- Billing GST is **not** automatically divided out. Set `billing_gst_included_twice` to `true` only after confirming the source billing logic and applicable tax treatment. Validate sample invoices against finance records.
- Negative/implausible LOS values are set missing. 30-day readmission is derived from the next admission after discharge.
- Bed occupancy is left blank unless bed capacity / staffed bed-days are supplied. Do not invent occupancy from admission counts. Add a hospital-date bed-capacity table and compute occupied bed-days / available staffed bed-days before presenting occupancy.

## 4. Feature design

- Frequency: total OPD + admission + lab + billing events within the lookback.
- Recency: days since latest recorded event.
- Value: total and average billed amount after approved GST correction.
- Growth: recent six-month event count compared with preceding six months.
- Seasonality: coefficient of variation of monthly event counts.
- Clinical/operational profile: average length of stay and whether a patient had any 30-day readmission.

The base entity is **patient**. Department/hospital segmentation requires changing the entity key and deciding how cross-hospital patient identities are reconciled.

## 5. Segmentation comparison

- RFM: reverse-scored recency, frequency and monetary quintiles; total score is split into balanced quantile groups.
- K-means: log transforms skewed count/value/recency variables, clips extreme growth/seasonality values, imputes missing values with medians and scales with RobustScaler.
- Candidate k values are evaluated using inertia (elbow) and silhouette score. The code prefers the highest silhouette among solutions where every cluster is at least 5% of the base. Inspect the plots and KPI table; do not accept a metric-only choice.
- Compare RFM and K-means profiles on frequency, revenue, LOS, readmission and (when available) occupancy. The final business choice should be the method with clearer KPI separation, stability and actionable segment sizes.

## 6. Outputs

`outputs/` contains patient features and assignments, RFM and K-means profile tables, k-selection scores, elbow/silhouette/segment-share charts, and (when both periods have sufficient overlap) a migration matrix/chart and stability summary.

## 7. Business-head presentation

Build a short deck from actual run outputs only. For each segment, use the profile table to confirm the name and action, and calculate an approved budget from `estimated_cost_inr_per_patient × segment patients`. Treat uplift targets as hypotheses until measured in a controlled pilot. The action-cost figures in this starter are planning assumptions, not vendor quotes.

## 8. Before production

1. Confirm patient identity resolution across all four hospitals.
2. Validate event timestamps, duplicates, cancelled bills, refunds and GST logic with source owners.
3. Replace keyword diagnosis grouping with a clinician-approved terminology map (ICD-10/SNOMED mapping where licensed and appropriate).
4. Add bed capacity and daily occupancy data.
5. Review privacy, access controls, retention, consent and applicable Indian health-data requirements.
6. Test on a held-out period; monitor segment drift monthly/quarterly.
7. Never upload identifiable health records, raw patient IDs, DOBs or billing exports to a public GitHub repository.

## 9. Limitations

This is a decision-support prototype, not a clinical risk model. RFM values reflect recorded utilisation and billing, not patient importance or clinical need. Avoid deprioritising vulnerable or high-need patients based on revenue. Use segments to improve access, continuity and operational support.
