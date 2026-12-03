# Sepsis Sub-Phenotypes from Organ-Dysfunction Data: K-Means on MIMIC-IV

Finding clinically meaningful patient subgroups among 25,570 adult ICU patients with sepsis, using organ-dysfunction measurements from the first 24 hours and a k-means model that is then followed across four 24-hour windows.

![Python](https://img.shields.io/badge/python-3-blue) ![Data](https://img.shields.io/badge/data-MIMIC--IV%20v3.1-lightgrey) ![Method](https://img.shields.io/badge/method-k--means%20clustering-green)

> **Not a clinical tool.** This is an exploratory analysis on a public research database. Nothing here should be used for patient care.

---

## Overview

Sepsis is not one disease: patients differ in which organs fail and how badly. This project asks whether simple, interpretable organ-dysfunction data can separate septic ICU patients into distinct subgroups, whether those subgroups differ in outcome, and how patients move between subgroups over the first four days.

**Pipeline in one line:** Sepsis-3 cohort → four 24-hour windows → 12 organ-dysfunction features → cleaning and imputation → k-means (k = 4, chosen by the elbow method) → outcomes and trajectories.

## Key results

- **Cohort:** 25,570 adults (first Sepsis-3 episode per patient). Median age 67 (IQR 55–77), mean 65.1. In-hospital mortality 15.8% (4,030 deaths).
- **Number of clusters:** the elbow method with both k-means++ and random initialisation points to **k = 4**. The drop in within-cluster sum of squares from k = 3 to k = 4 is the largest before the curve flattens (about 29.5K with k-means++ and 26.9K with random initialisation).
- **Four subgroups** (fitted on window 0, the first 24 hours):

| Cluster | n (%) | What distinguishes it | In-hospital mortality |
|---|---|---|---|
| 0 | 2,380 (9.3%) | Cardiovascular: vasopressor use and dose far above average | 13.2% |
| 1 | 11,003 (43.0%) | Low organ-dysfunction burden, near or below average on most features | 11.6% |
| 2 | 523 (2.0%) | Severe renal failure: CRRT, high creatinine and KDIGO stage | **46.3%** |
| 3 | 11,664 (45.6%) | Respiratory: more mechanical ventilation, lower PaO2/FiO2 | 18.8% |

- **Outcomes track the clusters.** The small renal cluster has by far the highest mortality and the longest ICU and hospital stays; the low-burden cluster has the lowest mortality.
- **Cluster membership over time.** Applying the window-0 model to windows 1–3 shows the low-burden cluster growing (11,003 → 17,433) and the cardiovascular cluster shrinking (2,380 → 1,032). **Read this with the limitation below**: patients who have left the ICU or died are still counted in later windows.

### Figures

| | |
|---|---|
| ![Age distribution](docs/figures/01_age_distribution.png) | ![ICU length of stay by outcome](docs/figures/02_icu_los_by_mortality.png) |
| ![Elbow, k-means++](docs/figures/04_elbow_kmeans_plusplus.png) | ![Elbow, random init](docs/figures/05_elbow_random_init.png) |
| ![Cluster profiles](docs/figures/06_cluster_feature_heatmap.png) | ![Outcomes by cluster](docs/figures/07_cluster_outcomes.png) |

![Cluster trajectories](docs/figures/08_cluster_trajectories_sankey.png)

## Method

**Cohort.** Adults (age ≥ 18) with sepsis according to the MIMIC-IV `sepsis3` derived table; first sepsis episode per patient. Time zero (T0) is the SOFA time of that episode.

**Windows.** Four consecutive, non-overlapping 24-hour windows from T0 (window 0 = first 24 hours, up to window 3), giving 102,280 patient-window rows.

**Features (12, across six organ systems).**

| System | Features |
|---|---|
| Liver | maximum total bilirubin, maximum INR |
| Coagulation | minimum platelets, minimum fibrinogen |
| Respiratory | minimum PaO2/FiO2 ratio, invasive ventilation flag |
| Renal | maximum creatinine, maximum KDIGO stage, CRRT flag |
| Cardiovascular | vasopressor flag, maximum norepinephrine-equivalent dose |
| Neurological | minimum Glasgow Coma Scale |

**Digital phenotyping.** A single function aggregates each measurement within each window (min, max or flag), handling both point-in-time measurements and drug or device intervals that overlap the window.

**Preprocessing.**
1. *Plausibility:* values outside clinically plausible limits are set to missing (for example 64 PaO2/FiO2 and 32 fibrinogen values removed).
2. *GCS and sedation:* in windows where the patient is mechanically ventilated, GCS below 15 is set to 15 (9,965 windows, 9.7% of all rows), so sedation does not drive the clustering.
3. *Missing data:* lab missingness is high before imputation (about 28% for platelets up to 93% for fibrinogen, 95% for vasopressor dose). Values are carried forward within a stay; anything still missing is filled with random values drawn from a normal reference range (flags default to 0, GCS to 15). The seed is fixed.
4. *Consistency:* vasopressor dose is forced to 0 whenever the vasopressor flag is 0.

**Clustering.** Features are standardised and clustered with k-means. The number of clusters is chosen with the elbow method over k = 1–10, run with both `k-means++` and `random` initialisation. The final model (k = 4, `k-means++`, fixed random state) is **fitted on window 0 only** and then used to assign windows 1–3.

## Repository structure

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/                               # no data committed (see data/README.md)
├── docs/figures/                       # figures used in this README
└── notebooks/
    ├── full_pipeline.ipynb             # whole analysis, run top to bottom in Colab
    ├── 01_cohort_and_eda/              # BigQuery login, sepsis cohort, outcomes, description
    ├── 02_data_acquisition/            # 24-hour windows, organ-dysfunction variables
    ├── 03_digital_phenotyping/         # window-level feature extraction
    ├── 04_preprocessing/               # plausibility, GCS adjustment, missing data
    ├── 05_clustering/                  # elbow method, k-means, cluster profiles
    └── 06_outcomes_and_trajectories/   # outcomes by cluster, Sankey, mortality by window
```

The section notebooks share variables, so they are for reading. To run the analysis, use [`notebooks/full_pipeline.ipynb`](notebooks/full_pipeline.ipynb) in Google Colab. The code is unchanged from the original notebook; outputs were removed.

## Data availability

This project uses **MIMIC-IV v3.1** from PhysioNet: https://physionet.org/content/mimiciv/3.1/

**The data is not included in this repository.** MIMIC-IV contains de-identified but sensitive patient records, and access is restricted under the PhysioNet Credentialed Health Data Use Agreement, which prohibits redistribution. No raw or patient-level data (patient or stay IDs, dates, output tables) is committed here.

To get access:
1. Create a PhysioNet account and become a credentialed user.
2. Complete the required human-subjects research training (CITI).
3. Sign the data use agreement for MIMIC-IV v3.1.
4. Request access via Google BigQuery on the PhysioNet page, using the Google account you sign in with in Colab.

The notebooks query BigQuery directly (`physionet-data.mimiciv_3_1_icu`, `..._hosp` and `..._derived`), so there is no local raw-data folder. See [`data/README.md`](data/README.md).

## Reproducing the results

1. Obtain access to MIMIC-IV v3.1 on BigQuery as above.
2. Open `notebooks/full_pipeline.ipynb` in **Google Colab**.
3. Replace `PROJECT_ID` in the BigQuery cell with **your own** Google Cloud project ID.
4. Run all cells from the top, in order. Seeds are fixed (imputation seed 98, k-means `random_state` 98).

Package versions were not recorded in the notebook. It was run on Google Colab's default Python environment; `requirements.txt` lists the packages without pinned versions.

> **Before committing any notebook you have run:** many cells print patient rows (IDs and timestamps). Clear all outputs first. The notebooks in this repo already have outputs removed.

## Limitations

- **The trajectory analysis keeps every patient in every window.** Each window has 25,570 rows, the Sankey diagram has no death or discharge nodes, and the cluster counts in each window add up to 25,570. For patients who have left the ICU or died, measurements are carried forward and then filled with random normal values, which probably moves them into the low-burden cluster. So the growth of Cluster 1 and the fall in the other clusters should not be read as clinical recovery. The mortality-by-window tables also use each patient's final hospital outcome, not death within the window. A cleaner analysis would drop patients once they leave the ICU and report how many remain and why others left.
- **Heavy missingness and a strong imputation assumption.** Filling unmeasured values with normal values assumes "not measured" means "clinically stable", and the clusters are partly shaped by that choice.
- **Cluster choice is a heuristic.** The elbow is judged by eye, and cluster stability (for example under resampling or different seeds) and alternative methods were not assessed.
- **Imputation was done on the whole cohort before clustering**, and there is no held-out data.
- **Single centre, first sepsis episode only,** and a Sepsis-3 definition taken from the MIMIC-IV derived table.
- **Associations, not causes.** Cluster labels such as "cardiovascular" or "respiratory" describe the feature profiles; they are not diagnoses.

**Possible next steps:** restrict later windows to patients still in the ICU; report death and discharge explicitly in the trajectory diagram; test cluster stability; compare other methods such as Gaussian mixtures or hierarchical clustering; add validation on another cohort.

## Generative AI declaration

Gemini (Google) was used to help debug SQL data-extraction scripts, optimise data-cleaning code and produce readable plots, and to check grammar in the written text. Suggested errors were corrected before the code was run on the full dataset. Reference limits and normal ranges used for plausibility checks and imputation were also suggested with the help of an AI assistant (Cogniti). A record of prompts and outputs is available on request.

## References

1. Johnson A, Bulgarelli L, Pollard T, Gow B, Moody B, Horng S, et al. MIMIC-IV (version 3.1). PhysioNet. 2024. https://doi.org/10.13026/kpb9-mt58
2. Johnson AEW, Bulgarelli L, Shen L, Pollard TJ, Horng S, Celi LA, et al. MIMIC-IV, a freely accessible electronic health record dataset. *Scientific Data*. 2023;10(1):1. https://doi.org/10.1038/s41597-022-01899-x
3. Goldberger AL, Amaral LAN, Glass L, Hausdorff JM, Ivanov PCh, Mark RG, et al. PhysioBank, PhysioToolkit, and PhysioNet: components of a new research resource for complex physiologic signals. *Circulation*. 2000;101(23):e215-e220.
4. Johnson AEW, Stone DJ, Celi LA, Pollard TJ. The MIMIC Code Repository: enabling reproducibility in critical care research. *J Am Med Inform Assoc*. 2018;25(1):32-39.
5. Singer M, Deutschman CS, Seymour CW, et al. The Third International Consensus Definitions for Sepsis and Septic Shock (Sepsis-3). *JAMA*. 2016;315(8):801-810.
6. Vincent JL, Moreno R, Takala J, et al. The SOFA (Sepsis-related Organ Failure Assessment) score to describe organ dysfunction/failure. *Intensive Care Med*. 1996;22:707-710.
7. Teasdale G, Jennett B. Assessment of coma and impaired consciousness: a practical scale. *Lancet*. 1974;2:81-84.
8. Kidney Disease: Improving Global Outcomes (KDIGO) Acute Kidney Injury Work Group. KDIGO Clinical Practice Guideline for Acute Kidney Injury. *Kidney Int Suppl*. 2012;2(1):1-138.
9. Lloyd SP. Least squares quantization in PCM. *IEEE Trans Inf Theory*. 1982;28(2):129-137.
10. Arthur D, Vassilvitskii S. k-means++: the advantages of careful seeding. *Proceedings of the 18th ACM-SIAM Symposium on Discrete Algorithms*. 2007:1027-1035.
11. Thorndike RL. Who belongs in the family? *Psychometrika*. 1953;18:267-276.
12. Pedregosa F, Varoquaux G, Gramfort A, et al. Scikit-learn: machine learning in Python. *J Mach Learn Res*. 2011;12:2825-2830.

## Author

**Citra Yasin Akbar Fadhlika (Afa)**

## License

<!-- Choose a license (for example MIT) and add a LICENSE file. -->
To be added.
