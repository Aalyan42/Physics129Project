# Companion to the final report

This document is for the authors. It is not part of the report. The report is [main.tex](main.tex), condensed to 10 pages. All numbers come from the notebook `ttH_yukawa_analysis.ipynb`; they are typed out in `main.tex` so that the file is easy to edit. The long version with all tables, cutflows, and cross-checks is kept as [`../extended_report/`](../extended_report/).

## 1. Final results

**Nominal** is the analysis as it was frozen before the unblinding (tag `nominal-v1`). **Corrected** differs only in the tHjb normalization, an error in the released metadata that was established after the unblinding.

| Quantity | Nominal | Corrected tHjb | Expected (SM) | Assumption |
|---|---|---|---|---|
| μ(ttH) | **1.97 +0.99 −0.81** | 1.93 +0.99 −0.81 | 1.00 +0.88 −0.72 | – |
| split of the uncertainty | +0.94 −0.81 (stat), +0.32 −0.13 (syst) | – | – | approximate, by quadrature |
| 95% interval of μ | 0.51 to 4.12 | – | – | – |
| Significance against μ = 0 | **2.81σ** (pseudo-experiments: 2.79σ) | 2.73σ | 1.46σ | – |
| Distance from the SM (μ = 1) | 1.2σ (p = 0.24) | 1.2σ | – | – |
| σ(ttH) × B(γγ) | 2.27 +1.11 −0.93 fb | 2.22 +1.11 −0.93 fb | 1.15 fb | – |
| σ(ttH) | 1.00 +0.49 −0.41 pb | 0.98 +0.49 −0.41 pb | 0.507 pb | B(γγ) fixed to the SM |
| \|κ_t\| | 1.41 +0.32 −0.33 | 1.39 +0.32 −0.33 | 1 | B(γγ) fixed, rate ∝ κ_t² |
| \|y_t\| | **1.39 +0.31 −0.33** | 1.38 +0.32 −0.33 | 0.991 | same |
| κ_t, all Higgs processes scaled, 68.3% | [−0.98, −0.59] ∪ [1.16, 2.88] | [−0.74, −0.45] ∪ [1.10, 2.97] | [−0.79, −0.27] ∪ [0.48, 3.75] | other couplings as in the SM |

Do not say: "evidence", "observation", "we found 12 ttH events", "κ_t is larger than in the SM", or "κ_t is positive".

## 2. Grading criteria

Section, table, and figure numbers refer to the condensed paper, `ttH_final_report.pdf`.

| # | Criterion | Where in the paper | Status |
|---|---|---|---|
| 1 | Signatures of Higgs production and decay | I C, III A; Table I, Fig. 2 | met |
| 2 | Concept of background | I C, II E | met |
| 3 | Identifying backgrounds from signal signatures | I C, III A; Figs. 2, 3 | met |
| 4 | Coupling, cross section, and event rate | I A, I B (Eqs. 2 to 4), III D, III F | met |
| 5 | Dependence on several couplings | I B, III F; Fig. 1 | met, in words: the fit with κ_t in all processes is summarized, the plot was removed |
| 6 | Differential cross section | I B, III A; Fig. 2 | **partly met**: explained, and *reconstructed* distributions are shown. No differential cross section is measured (no unfolding) |
| 7 | Role of Monte Carlo simulation | II A, II E | met |
| 8 | Event selection: rejection versus loss of signal | II B, II C, III A; Tables I, II | met |
| 9 | Uncertainty, significance, central value | II C, II F, III E | met |
| 10 | Categorization | II D, III B, III C; Tables II, III | met |
| 11 | Targeted top-quark selection | II B, III A; Figs. 2, 3 | met |
| 12 | Machine learning | II D, III B, Appendix A; Fig. 6 | met for the hadronic region. The leptonic BDT was trained, failed the validation, and was dropped |
| 13 | Log-likelihood analysis | II F, III D, III E; Figs. 4, 5 | met |
| 14 | Systematic uncertainties | II E, Appendix B; Table V | met. The sizes of some sources are assumptions, marked as such |
| 15 | Independent optimization and testing | II C, III B, III C | **partly met**: the training sample is independent and the signal region was blinded. The boundaries were chosen on the events that also give the *expected* sensitivity. A nested test puts the resulting optimism at 0.020 of δμ ≈ 0.79 |

The results the specification asks for: μ (Eq. 12), κ_t (Eq. 13), significance (III E), ΔNLL scan (Fig. 5), sensitivity step by step (Table II), all results together (Table IV).

## 3. Main differences from the ATLAS analysis (arXiv:1802.04146)

* No trigger requirement. The diphoton trigger decision is not released.
* Released loose isolation flag instead of the published isolation requirements.
* Looser leptonic region: at least one jet instead of two, at least one b-tagged.
* BDT with 21 variables instead of five, settings from a course exercise, not tuned.
* Three categories instead of five for ttH. No tH categories; tH is fixed to its prediction.
* Gaussian peak instead of a double-sided Crystal Ball function.
* Exponential in all categories. ATLAS uses a power law in the leptonic one.
* Binned instead of unbinned likelihood.
* The sizes of the photon, trigger, and jet-energy uncertainties are assumed.

## 4. What to be ready to defend

1. **The hadronic BDT would also miss two of the conditions fixed beforehand for the leptonic one** (AUC gap 0.025 instead of 0.02, and the KS p-values). It was kept by judgment. The report says so in Appendix A.
2. **The tHjb metadata error.** The nominal result uses the wrong value because it was frozen. The effect on μ is −0.04, but it decides which sign of κ_t is preferred.
3. **ttH efficiency 33.0%, ATLAS 39.1%.** The cause is unknown.
4. **The excess comes from Hadronic 2.** Without it, μ = 1.28 and the significance is 1.45σ.
5. **Hadronic 1 fails the plain ATLAS spurious-signal criterion** and passes only with the allowance for template statistics. Removing it does not change μ.
6. **The leptonic background is not represented** by the control sample. No ttγγ simulation is released.
7. **The observed ATLAS value is 0.5** with largely the same collisions, and ours is 1.97. The difference could not be traced to individual events.
8. **κ_t-dependent acceptance of tH** is not modeled.
9. **The documentation does not say** for which isolation requirement the photon scale factor was derived.

## 5. Information you need to supply or confirm

* **Author line.** None of the documents names the authors. "Aalyan Aamir" is inferred from your account and file names. Confirm it, and add your lab partner if the report is joint. Change it in `main.tex` (the `\author` line) and in the `Repository` entry of `references.bib`.
* **Your own words.** The project specification asks for the Method in your own words. Treat this text as a draft to revise, and check what the course expects you to disclose about the use of AI tools.
* **The acknowledgments.** Add anyone who helped.
* **Figure labels.** Some figures carry an "ATLAS Open Data" label from the plotting style. The text states that the work is not endorsed by ATLAS.
* ATLAS-CONF-2019-004 could not be opened and is not cited.

## 6. Decisions made while writing

1. **Structure.** The specification requires exactly four sections: Introduction, Method, Results, Conclusion. The workflow of last year's example paper (physics, dataset, event selection, statistics, conclusion) is nested inside them.
2. **What was cut** from the 32-page version: all appendices, the full cutflows, the origin-of-choices table, the complete systematics list, the table of alternative fits, the table of κ_t sets, the ATLAS comparison table, and 17 figures. They remain in the extended report.
3. **What was added:** Feynman diagrams (Fig. 1, drawn in LaTeX) and Table I, which combines cross sections with a short cutflow.
4. **Headline numbers.** The frozen nominal result is the headline. The corrected one is given in the text (III G) and never replaces it.
5. **The sign of κ_t.** The best fit of the full model is at negative κ_t by a negligible amount. The report treats the two signs as equally compatible with the data.
6. **Comparison with ATLAS.** No number of standard deviations is quoted for the difference, because the data sets overlap.
7. **Symbols.** The resonant background count is called R (H in the notebook), to avoid confusion with the Higgs boson.
8. **Revision of 13 December.** The paper now follows one argument: signature, filters, count, coupling. Removed: the inclusive mass spectrum, the BDT score plot, and the rate-versus-κ_t plot. Fig. 2 was redrawn with three panels. The BDT validation and the systematics table moved to the appendices. The results table has one column of measured values.
9. **Branching fraction.** It is applied once. The event weight uses cross section × filter efficiency × K factor from the files, and the filter efficiency is the 0.227%. The produced yields reproduce σ × B × L within 0.5% for the five main processes.
