# Data

**No data is included in this repository.**

This project uses **MIMIC-IV v3.1** from PhysioNet. It contains de-identified but sensitive patient records, and access is restricted under the PhysioNet Credentialed Health Data Use Agreement, which prohibits redistribution. For that reason this folder is intentionally empty.

## How the notebooks get their data

The notebooks query MIMIC-IV directly in **Google BigQuery**, so nothing is downloaded locally:

| Source | BigQuery dataset |
|---|---|
| ICU module (ICU stays) | `physionet-data.mimiciv_3_1_icu` |
| Hospital module (patients, admissions) | `physionet-data.mimiciv_3_1_hosp` |
| Derived tables (sepsis3, labs, ventilation, KDIGO, CRRT, vasopressors, GCS) | `physionet-data.mimiciv_3_1_derived` |

## How to get access

1. Create a PhysioNet account and become a credentialed user.
2. Complete the required human-subjects research training (CITI).
3. Sign the data use agreement for MIMIC-IV v3.1: https://physionet.org/content/mimiciv/3.1/
4. On the PhysioNet page, use *Request access using Google BigQuery* with the same Google account you use in Colab.

## Never commit

Any table, CSV or notebook output that contains patient-level rows (subject, hospital or ICU stay IDs, timestamps). `.gitignore` blocks the common file types, but notebook outputs must be cleared by hand.
