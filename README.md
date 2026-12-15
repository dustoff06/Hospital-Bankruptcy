# Hospital Bankruptcy: Prediction and Geographic Risk Surveillance

Research code and replication materials for two related studies of hospital financial vulnerability in the United States.

## 1. Published BRKFSST model

**The Predictive Factors of US Hospital Bankruptcy: A Multi-Model Comparison**  
*Health Care Management Science* (2026). https://doi.org/10.1007/s10729-025-09750-6

The original research develops and compares hospital bankruptcy prediction models, including BRKFSST, using longitudinal hospital financial and operational data. BRKFSST provides a financial risk-screening score for identifying and prioritizing vulnerable hospitals; a high-risk classification does not guarantee a subsequent bankruptcy.

- [Original R Markdown analysis](https://github.com/dustoff06/Hospital-Bankruptcy/blob/code/bankruptcy%20final%20code%20as%20of%209%2023%2025%20%20v2.Rmd)
- [Original model-development datasets](https://github.com/dustoff06/Hospital-Bankruptcy/tree/data)
- [Archived manuscript materials](https://github.com/dustoff06/Hospital-Bankruptcy/tree/paper)

The original analysis uses R 4.5.0. Open the R Markdown file in RStudio and run the chunks or knit to HTML. The original [R environment instructions](https://github.com/dustoff06/Hospital-Bankruptcy/blob/code/README.md) are retained.

## 2. Geographic Patterns of Predicted Hospital Bankruptcy Risk in the United States

Companion study submitted to *Health Services Research* (revision in progress).

This study extends the published BRKFSST model to geographic surveillance and operational prioritization. The published coefficients are held fixed; the analysis does not refit the model or optimize its thresholds against the historical evaluation outcomes.

### Replication notebook

[**HSR_Replication.ipynb**]([https://github.com/dustoff06/Hospital-Bankruptcy/blob/code/HSR_Replication.ipynb](https://github.com/dustoff06/Hospital-Bankruptcy/blob/code/HSR_Replication_v6.ipynb))
[**HSR_Replication.ipynb**]()

The unified Python notebook is the intended canonical replication artifact for the companion study. The notebook is already present on the `code` branch; the final manuscript-aligned v6 notebook and its complete input bundle are being prepared for release.

The analytical workflow covers:

- Data preparation, exact calendar-year lags, predictor summaries and sample selection.
- Rural and urban risk comparisons and average marginal effects.
- Global and local Moran's I, nearest-neighbor and distance-band sensitivity, multiple-testing adjustment and binary spatial clustering.
- Input- and score-level winsorization sensitivity.
- State and Hospital Referral Region comparisons and geographic visualization.
- Longitudinal risk stability, matched-facility transitions and deterioration clustering.
- Historical bankruptcy screening, risk enrichment, restrictive thresholds and top-k prioritization.
- Ownership and geographic representativeness, and manuscript table generation (final v6 additions).

### Risk categories

The companion study retains the four published BRKFSST log-odds categories. For operational prioritization, it additionally subdivides the published High Risk category at 2.0.

| Category | Log-odds interval |
| --- | --- |
| Negligible | below -3.0 |
| Low | -3.0 to below -0.5 |
| Elevated | -0.5 to below 0.5 |
| High (operational subdivision) | 0.5 to below 2.0 |
| Extreme (operational subdivision) | 2.0 or greater |

Extreme Risk is an additional screening tier, not a modification to the published model. Historical observed bankruptcy events and contemporary screening classifications are reported separately.

### Python environment and execution

Use Python 3.12 in a dedicated virtual environment. The notebook imports NumPy, pandas, SciPy, scikit-learn, Matplotlib, GeoPandas and IPython; Excel input requires openpyxl. The final dependency specification will accompany the release.

```bash
git clone --branch code https://github.com/dustoff06/Hospital-Bankruptcy.git
cd Hospital-Bankruptcy
python -m venv .venv
source .venv/bin/activate
python -m pip install numpy==2.2.6 pandas==2.2.3 scipy==1.17.0 scikit-learn==1.8.0 matplotlib==3.10.8 geopandas openpyxl jupyterlab ipykernel
jupyter lab
```

On Windows PowerShell, activate the environment with `.venv\\Scripts\\Activate.ps1` instead.

Open `HSR_Replication.ipynb`, review the configuration cell, select **Restart Kernel and Run All**, and save the executed notebook. Outputs are written to `hsr_results/`.

### Required HSR inputs

The notebook expects the following inputs in its working directory or a `Brad New/` subdirectory, with historical workbooks grouped together. Paths can be changed in the configuration cell.

| File | Purpose |
| --- | --- |
| `BRKFSST.xlsx` | Scored contemporary hospital cohort |
| `STAC_2006_2025_Final_Panel_Cleaned.csv` | Longitudinal financial and operational panel |
| `ZipHsaHrr19.csv` | ZIP-to-referral-region crosswalk |
| `FINAL with Becker 2022.xlsx` | Historical bankruptcy evaluation |
| `FINAL 2022 Analysis from Becker.xlsx` | Historical outcome labels |
| `bankrupt2cleaning.xlsx` | Historical event records |
| `tl_2025_us_state.shp` and accompanying shapefile components | State boundaries for geographic analysis |

The existing `data` branch contains original BRKFSST model-development datasets; it is not yet the complete HSR input bundle. Input availability and redistribution permissions will be documented before the final release. A notebook alone is not sufficient for independent end-to-end reproduction without these inputs.

### Reproducibility

- Fixed random seed: `20261214`.
- Spatial permutation tests: 999 permutations.
- Historical bootstrap intervals: 2,000 replications.
- Primary contemporary analytical sample: 3,231 hospitals.
- Matched 2024–2025 sample: 1,275 hospitals.
- Historical Becker scored cohort: 2,433 hospitals with 11 observed bankruptcy events.
- Published BRKFSST coefficients remain unchanged.

The notebook records analytical provenance and generates tables and figures programmatically. Hospital-level private outputs are disabled by default. The final release should be cited by its immutable commit or release tag once available.

## Repository organization

| Branch | Contents |
| --- | --- |
| [main](https://github.com/dustoff06/Hospital-Bankruptcy/tree/main) | Project overview and replication instructions |
| [code](https://github.com/dustoff06/Hospital-Bankruptcy/tree/code) | Original BRKFSST R Markdown and companion HSR Python notebook |
| [data](https://github.com/dustoff06/Hospital-Bankruptcy/tree/data) | Original model-development datasets |
| [paper](https://github.com/dustoff06/Hospital-Bankruptcy/tree/paper) | Archived manuscript materials |

## Citation and data use

Cite the published BRKFSST article using the DOI above when using the model. Citation details for the HSR companion study will be added following publication. Consult the original data providers and repository maintainer regarding reuse and redistribution of source data. Public repository access does not itself establish a license for third-party datasets.

For questions or replication issues, use the [repository issue tracker](https://github.com/dustoff06/Hospital-Bankruptcy/issues) or contact the repository maintainer.
