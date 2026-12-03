# 02 · Data acquisition

Creates four consecutive 24-hour windows per patient from time zero, then pulls the organ-dysfunction variables from the MIMIC-IV derived tables: liver (bilirubin, INR), coagulation (platelets, fibrinogen), respiratory (PaO2/FiO2, ventilation), renal (creatinine, KDIGO stage, CRRT), cardiovascular (vasopressors) and neurological (GCS).

**Notebook:** `01_windows_and_organ_variables`
**Hands on:** `df_window_sepsis` and one dataframe per variable.
