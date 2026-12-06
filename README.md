# 🛰️ Automated Data Ingestion & Missing-Value Quality Pipeline for NASA TESS Time-Series

End-to-end Python data engineering and time-series quality control pipeline developed during postdoctoral research at **Observatorio Astronómico de Córdoba (UNC) & CONICET**.

## 🎯 Project Objective
Design a reproducible workflow to filter target catalogs, automate the ingestion of high-cadence photometric time series (PDCSAP light curves) from NASA's **Transiting Exoplanet Survey Satellite (TESS)**, and evaluate global vs. local missing-data (`NaN`) patterns prior to signal extraction and anomaly detection.

## 🏗️ Pipeline Architecture & Repository Structure
* **`Scripts/`** — Modular Python pipeline for data acquisition and quality auditing:
  * `sample_TESS.py`: Target catalog filtering and sample cohort generation (`Sample.csv`, `Tess_Sample.csv`).
  * `download_PDC.py`: Automated retrieval and parsing of Pre-search Data Conditioning (`PDC`) time-series files (e.g., `61Vir_pdc_lc.txt`).
  * `null_PDCSAP_global.py`: Macro-level completeness profiling and global missing-value rate analysis across time-series cohorts.
  * `null_PDCSAP_local.py`: Windowed/local gap detection in `PDCSAP` flux measurements to identify instrumental dropouts and data discontinuities.
* **`Sample_Selection/`** — Curated tabular subsets (`Data/`) and diagnostic visualizations (`Figures/Figure 1.png`, `Figure 2.png`, `Figure 4.png`) documenting sample distribution and data completeness.
* **`figuras-tessproject/`** — Pipeline workflow diagrams (`dataset_tess.png`) and data-source architecture assets.

## 🔍 Key Technical Highlights
* **Automated Time-Series ETL:** Programmatic sample selection and batch ingestion of multi-sector observational time series.
* **Granular Data Quality Diagnostics:** Dual-scale (`global` vs. `local`) missing-value auditing on `PDCSAP` flux series to prevent bias in downstream periodicity and transit-detection algorithms.
* **Reproducible Research Standards:** Decoupled script architecture separating sample definition, raw data download, and null-pattern diagnostics.

### Pipeline & Diagnostic Visuals
![TESS Dataset Architecture](figuras-tessproject/dataset_tess.png)
![Sample & Completeness Diagnostics](Sample_Selection/Figures/Figure%201.png)

## 🛠️ Tech Stack
Python • Pandas • NumPy • SciPy • Astropy / Lightkurve • Matplotlib
