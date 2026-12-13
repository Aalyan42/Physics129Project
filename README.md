# Physics129Project
Fall 2026 Physics 129 Final Project — measure the strength of the Higgs–top Yukawa interaction from ATLAS data,
using $t\bar tH$ production with $H\to\gamma\gamma$ in the 2015–2016 ATLAS Open Data (13 TeV, 36.1 fb⁻¹).

The whole analysis is in one notebook: **[`ttH_yukawa_analysis.ipynb`](ttH_yukawa_analysis.ipynb)**. All plots are also
saved in [`figures/`](figures/) for the report.

| Part | Content | Status |
|---|---|---|
| 0 | Setup, samples, cross-section checks | done |
| 1 | Diphoton selection, $m_{\gamma\gamma}$, trigger study, inclusive sensitivity | done |
| 2 | Top-quark (hadronic / leptonic) selection, b-tag working-point choice | done |
| 3 | XGBoost BDTs (hadronic kept; leptonic falls back to cut-based) | done |
| 4 | Signal-purity categories (2 hadronic BDT categories + 1 leptonic) | done |
| 5 | Signal and background models, efficiency, systematic uncertainties | done |
| 6 | Likelihood fit, expected results, unblinding: $\mu_{t\bar tH}=1.97^{+0.99}_{-0.81}$, $Z=2.8\sigma$ | done |
| 7 | Top Yukawa coupling: $\kappa_t=1.41^{+0.32}_{-0.33}$ ($\mathcal{B}_{\gamma\gamma}$ fixed), interpretations, final results | done |
| 8 | Summary, limitations, grading-point map | done |
| 9 | Validation after unblinding (nominal result unchanged, git tag `nominal-v1`) | done |

## Report

| File | Content |
|---|---|
| [`report/validation_report.md`](report/validation_report.md) | every issue of the technical review: what was checked, numbers, decisions, open points |
| [`report/ttH_final_report.pdf`](report/ttH_final_report.pdf) | **the final report** (10 pages) |
| [`report/ttH_final_report_overleaf.zip`](report/ttH_final_report_overleaf.zip) | its LaTeX source for Overleaf (New Project → Upload Project), also in [`report/final_report/`](report/final_report/) |
| [`report/final_report/companion.md`](report/final_report/companion.md) | final numbers, grading-criteria table, differences from ATLAS, open points, writing decisions |
| [`report/ttH_extended_report.pdf`](report/ttH_extended_report.pdf) | extended version (32 pages) with full cutflows, all systematic uncertainties, and additional figures; source in [`report/extended_report/`](report/extended_report/) |
| [`report/ttH_manuscript.pdf`](report/ttH_manuscript.pdf), [`.zip`](report/ttH_manuscript_overleaf.zip) | earlier, shorter draft, superseded by the final report |
| [`results/`](results/) | all result tables (CSV) and `report_numbers.tex`, written by Part 9 of the notebook |

The numbers in the extended report are read from `numbers.tex`, a copy of `results/report_numbers.tex`. In the final report they are typed out.

## Setup

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m ipykernel install --user --name physics129 --display-name "Python (Physics129)"
```
Open the notebook with the **Python (Physics129)** kernel.

## Input files (not in git — about 10.5 GB)

The ROOT files are too large for GitHub. Download them from the CERN Open Data Portal into `rootfiles/`:

* **Data** (`rootfiles/`): all 16 files of the *GamGam* skim, CERN record
  [93915](https://opendata.cern.ch/record/93915) — `ODEO_FEB2025_v0_GamGam_data15_period{D,E,F,G,H,J}.GamGam.root` and
  `ODEO_FEB2025_v0_GamGam_data16_period{A,B,C,D,E,F,G,I,K,L}.GamGam.root` (9.3 GB).
* **Monte Carlo** (`rootfiles/mc/`): from CERN record [93922](https://opendata.cern.ch/record/93922), the files
  `ODEO_FEB2025_v0_GamGam_mc_<DSID>.*.GamGam.root` for these DSIDs (1.2 GB):

| Role | DSIDs |
|---|---|
| $t\bar tH$ signal | 346525 |
| Other Higgs (ggF, VBF, WH, ZH, ggZH, tHjb, tWH) | 343981, 346214, 345317, 345318, 345319, 345061, 346188, 346486 |
| Continuum ($\gamma\gamma$, $t\bar t\gamma$, $t\bar t$) | 364352, 410389, 410087, 410470, 410471 |
| Alternative generators (systematics) | 346526, 346189, 346797 |

The first notebook run reads every ROOT file (~15 min) and writes a Parquet cache to `cache/`; later runs take ~15 min in total.
The 84 000 pseudo-experiments of Part 9 are read from `results/pseudo_experiments.npz`; set `RERUN_PSEUDO_EXPERIMENTS = True` to regenerate them (~25 min).
Set `REBUILD_CACHE = True` in the configuration cell to force a re-read.

## Blinding
Data with $120 < m_{\gamma\gamma} < 130$ GeV were hidden in every plot and fit until Part 6. The analysis was frozen (commit `2c78ce0`) before the data were unblinded once.
