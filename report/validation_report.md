# Validation report: ttH, H→γγ in ATLAS Open Data

12 December 2026. Covers the review "129analysisforoverleaf" (Parts 1–8). Calculations: Part 9 of [`ttH_yukawa_analysis.ipynb`](../ttH_yukawa_analysis.ipynb); tables: [`results/`](../results/).

## 1. Outcome

**The nominal measurement stands and was not changed.** It is the state of git tag `nominal-v1` (commit `234c0dd`). No selection, BDT threshold, category boundary or background model was altered after unblinding.

| Quantity | Nominal | With the corrected tHjb cross section | Standard Model |
|---|---|---|---|
| σ(ttH) × B(H→γγ) | 2.27 +1.11 −0.93 fb | 2.22 +1.11 −0.93 fb | 1.15 fb |
| σ(ttH), B fixed | 1.00 +0.49 −0.41 pb | 0.98 +0.49 −0.41 pb | 0.507 pb |
| μ(ttH) | **1.97 +0.99 −0.81** | 1.93 +0.99 −0.81 | 1 |
| Significance against μ = 0 | **2.81σ** (pseudo-experiments: 2.79σ); expected 1.46σ | 2.73σ; expected 1.44σ | |
| Distance from μ = 1 | 1.2σ | 1.2σ | |
| \|κ_t\|, B fixed | **1.41 +0.32 −0.33** | 1.39 +0.32 −0.33 | 1 |
| \|y_t\|, B fixed | 1.39 +0.31 −0.33 | 1.38 +0.32 −0.33 | 0.991 |

### Mandatory corrections (errors that were found)

| # | Error | Consequence |
|---|---|---|
| M1 | The tHjb sample carries the s-channel cross section, but contains t-channel events (metadata error). | μ 1.97 → 1.93. Reported as a documented alternative; the nominal value is kept. |
| M2 | Part 7 used an 8 TeV ggF formula, and used it for the H→gg width too. | Extended coupling result only: the global minimum moves from κ_t = +1.96 to −0.79, with a likelihood difference of only 0.06. |
| M3 | Part 7 reported the outermost scan points as one interval. | "[1.15, 2.90]" becomes the set [−0.98, −0.59] ∪ [1.16, 2.88] at 68.3%. |
| M4 | Wrong or too strong statements: "evidence in size"; "is an upward fluctuation"; "0.85 and 0.31"; "intervals 10% too narrow"; "Open Data provides no variations"; "ATLAS used 77%" (it used 70%); the source of the e–γ veto. | Text only. |

### Optional extensions (done because they were feasible)

84 000 pseudo-experiments; an independent fit engine; leave-one-category-out fits; alternative background functions; full-MC signal shape; jet-energy-resolution variations; a bootstrap and a nested train/optimise/test study; a like-for-like yield comparison with ATLAS.

## 2. What changed in the notebook

* **Parts 0–8, code:** unchanged. All 94 code cells, their printed outputs and all figures are identical to `nominal-v1` after a complete new run.
* **Parts 0–6.3, text (frozen before unblinding):** unchanged, except one new row in the opening table of contents. Superseded statements are listed in Section 9.11.
* **Parts 6.4–8, text:** wrong statements corrected and marked "*[Corrected …]*".
* **Part 9:** new.

**Update, 13 December 2026:** all notebook text was later shortened to brief working notes. Code, outputs, and section numbers are unchanged (except 8.1 to 8.5, which were merged). The marks and the list of superseded statements were dropped, and only the corrected statements were kept. The version described above, with its full text, is commit `a62f86f`.

## 3. Issue by issue

Each entry gives: **Confirmed?** · what was done · numbers · decision and reason · what remains open · **the claim the report should make**. "Notebook" says whether anything outside Part 9 changed.

### 3.1 tHjb normalisation (review 1, 2, 5, 6, 7.3.10)

* **Confirmed: yes, the metadata are wrong.**
* **Investigation.** The official job options of DSID 346188 generate `p p > h t1 b1 j $$ w+ w- [QCD]`: a light jet is in the final state and s-channel W bosons are excluded, so this is t-channel tHjb (4-flavour scheme). There is no generator filter besides H→γγ.
  The metadata value, 0.002879 pb, is exactly the YR4 **s-channel** cross section at 125.00 GeV. The YR4 t-channel value is 0.07425 pb. The generator's own cross section (sum of weights / events) is 0.0609 pb; J. Dickinson's thesis gives 0.0606 pb for the same setup (Table 2.5) and normalises it to σ×B = 0.169 fb, i.e. 0.0744 pb (Table 5.6). All three tHjb samples in the release (346188, 346414, 346602) carry the same value.
  Independent check: ATLAS expects 2.2 selected tHq events in 36.1 fb⁻¹ (PRD 98 (2018) 052005, Table 5). After our photon selection the t-channel value gives 1.9 and the metadata value 0.07.
* **Numbers (metadata → t-channel).** tHjb yield: Hadronic 2 0.003 → 0.070, Hadronic 1 0.006 → 0.154, Leptonic 0.006 → 0.152 events. ttH share of the Higgs events (full range): 78 → 76%, 58 → 55%, 95 → 90%.
  Observed μ 1.974 → 1.930, Z 2.81 → 2.73; expected uncertainty +0.88 −0.72 → +0.89 −0.72.

| All Higgs modes scaled with κ_t (observed) | Metadata | t-channel |
|---|---|---|
| Best κ_t > 0 | 1.95 | 1.93 |
| Best κ_t < 0 | −0.79 | −0.60 |
| NLL(negative) − NLL(positive) | −0.06 | +0.28 |
| Global 68.3% set | [−0.98, −0.59] ∪ [1.16, 2.88] | [−0.74, −0.45] ∪ [1.10, 2.97] |
| Global 95% set | [−1.16, −0.37] ∪ [0.70, 3.46] | [−0.96, −0.14] ∪ [0.63, 3.51] |

* **Decision.** The nominal result keeps the released metadata, because it was frozen that way and the original measurement is to be preserved. The corrected result is quoted next to it. The earlier revert was right at the time: the evidence then was only the size of the number.
* **Open.** The finding has not been confirmed by the ATLAS Open Data team. It would be worth reporting to them.
* **Claim.** "The released tHjb cross section is the s-channel value for a t-channel sample. Correcting it lowers μ by 0.04, about 5% of its uncertainty, and changes which sign of κ_t is marginally favoured in the extended interpretation."

### 3.2 Positive Poisson predictions (review 6)

* **Confirmed as a weakness of the code; it had no effect.**
* A new engine rejects any point with a bin prediction ≤ 0. It reproduces the Part 6 predictions to 2×10⁻¹⁵ events per bin at 200 random points. Over all 922 profile fits, the smallest prediction is 0.21 events. At the best fit, a bin would first turn negative at μ = −0.91 (Leptonic), −1.33 (Hadronic 2) and −10.4 (Hadronic 1).
* **Claim.** "All expected bin contents are positive at the best fit and at every scan point used; unphysical parameter points are rejected."

### 3.3 Convergence, profile likelihood and MINOS (review 6)

* **No problem found.** 922 of 922 fits are valid, the largest estimated distance to the minimum is 6×10⁻⁵, and no parameter is at a limit. Six starting values (−1 to 6) give μ = 1.973–1.979 with the same likelihood. A 100 times tighter tolerance changes −ln L by 5×10⁻⁶.
* Root finding, MINOS and the Part 6 scan agree to 0.002: −0.816/+0.993, −0.815/+0.994 and −0.815/+0.994. The 95% interval is [0.51, 4.12].
* **Claim.** "The interval is numerically stable to 0.002."

### 3.4 Disconnected coupling sets; global versus conditional (review 7.3.5–7.3.7, 7.3.11)

* **Confirmed.** The old routine joined regions and used only scan points. The new one finds every connected region and refines each edge by root finding. Fits start from 12 values between −2.5 and 4.

| Observed, nominal tHjb, verified formulas | Global set, 68.3% | Global set, 95% | κ_t > 0 *assumed*, 68.3% |
|---|---|---|---|
| B(γγ) fixed | [−1.72, −1.08] ∪ [1.08, 1.72] | [−2.03, −0.71] ∪ [0.71, 2.03] | [1.08, 1.72] |
| (a) B(γγ) varies for ttH only | [−1.13, −0.73] ∪ [1.13, 2.96] | [−1.31, −0.49] ∪ [0.63, 3.64] | [1.10, 3.00] |
| (b) all Higgs modes scaled | [−0.98, −0.59] ∪ [1.16, 2.88] | [−1.16, −0.37] ∪ [0.70, 3.46] | [1.12, 2.92] |

| Expected for the SM | Global set, 68.3% | Global set, 95% |
|---|---|---|
| B(γγ) fixed | [−1.37, −0.53] ∪ [0.53, 1.37] | [−1.71, 1.71] |
| (a) | [−0.91, −0.38] ∪ [0.45, 3.90] | [−1.12, 4.30*] |
| (b) | [−0.79, −0.27] ∪ [0.48, 3.75] | [−0.99, 4.30*] |

  \* limit of the scan, not an exclusion. The scan ends at 4.3 because the rounded γγ-width formula becomes negative between 4.35 and 5.22.
* **Global minimum** of (b): κ_t = −0.79; the positive minimum (1.95) is only 0.06 higher in −ln L. No preference.
* **Local maximum of the ttH→γγ rate:** 1.70 × SM at κ_t = 1.98, for 0 < κ_t < 4.3 and these formulas (1.64 at 1.93 with the leading-order amplitude). It is not a general upper bound.
* **κ_t = 0:** −2ΔlnL gives 2.8σ with B(γγ) fixed (identical to μ = 0 by construction) and 2.8σ in (b), or 2.3σ in (b) with the corrected tHjb value.
* **Physical boundary:** the clipping at zero in `kappa_from_mu()` is never active in any quoted 68% interval. The expected 95% interval in μ reaches below 0; there the |κ_t| interval starts at 0.
* **Claim.** "With B(γγ) fixed, |κ_t| = 1.41 +0.32 −0.33. If the coupling also acts in the decay and the other production modes, the 68% set is [−0.98, −0.59] ∪ [1.16, 2.88]. The sign is not determined."

### 3.5 Sources of the coupling formulas (review 7.3.1–7.3.4)

* **Confirmed: partly wrong.** ATLAS, PRD 101 (2020) 012002, Table 9 (13 TeV) is the source for all of them.

| Formula | Part 7 | Verified | Status |
|---|---|---|---|
| Γ(γγ) | 1.59 − 0.67κ + 0.07κ² | same | confirmed |
| σ(tHq), σ(tWH) | 2.63κ² + 3.58 − 5.21κ; 2.91κ² + 2.31 − 4.22κ | same; also CMS, PRD 99 (2019) 092005, Section 4 | confirmed |
| σ(ggF) | 1.06κ² − 0.07κ + 0.01 | 1.04κ² − 0.04κ + 0.002 | 8 TeV formula (JHEP 08 (2016) 045, Table 4) |
| Γ(gg) | as ggF | 1.11κ² − 0.12κ + 0.01 | wrong use |
| Γ(Zγ), σ(gg→ZH) | neglected | 1.12 − 0.12κ; 2.46 + 0.46κ² − 1.90κ | added |

* The sum 1.59 − 0.67 + 0.07 = 0.99 comes from rounding, so dividing by it is justified. A direct one-loop calculation gives 1.641 − 0.720κ + 0.079κ² (sum 1.000; amplitudes W −8.32, top +1.84) and confirms the shape.
* Branching ratios (YR4, 125.00 GeV): gg 8.187%, γγ 0.2270%, Zγ 0.1533%.
* **Open.** One coupling is varied, all others are fixed at 1, and no undetected decays are allowed. Selection efficiencies are assumed not to depend on κ_t. For tH, whose kinematics change with κ_t, this is an approximation that matters on the negative branch; no coupling-varied samples are in the release.
* **Claim.** "An illustrative one-parameter interpretation in the κ framework", not a precision coupling fit.

### 3.6 Closure between Parts 6 and 7 at the SM point (review 7.3.8)

* **No problem found.** At κ_t = 1 and μ = 1, all 165 bins agree to 9×10⁻¹⁶ events and −ln L to 4×10⁻¹⁴, at the nominal point and at 200 random nuisance configurations.

### 3.7 Hadronic 1 and the spurious signal (review 5, 8.3)

* **Confirmed, with a more precise verdict.** The ATLAS criterion is |N_sp| < 10% of the expected signal **or** < 20% of its statistical uncertainty σ_S, with N_sp the largest value for masses 121–129 GeV (PRD 98 (2018) 052005, Section 6.2). For low-statistics templates N_sp is first reduced by twice its template uncertainty (Dickinson thesis, eq. 6.9).

| Category | N_sp ± template unc. | \|N_sp\| / expected ttH | \|N_sp\| / σ_S | Plain criterion | With allowance |
|---|---|---|---|---|---|
| Hadronic 2 | −0.12 ± 0.16 | 6% | 6% | pass | pass |
| Hadronic 1 | −1.21 ± 0.49 | 81% | 26% | **fail** | pass (0.23 events) |
| Leptonic | −0.12 ± 0.21 | 5% | 7% | pass | pass |

* The templates had included control events used to train the BDT. Without them Hadronic 1 gives −1.50 ± 0.68: same conclusion.
* Without Hadronic 1 the result is μ = 1.97 +1.02 −0.83, Z = 2.77 (expected 1.44): unchanged. Doubling all spurious-signal uncertainties gives Z = 2.76.
* **Double counting:** none. The spurious signal comes from control-region data, while the continuum parameters are fitted to signal-region data. For Hadronic 2 and Leptonic the assigned value is the statistical precision of the *template*, which is a conservative floor.
* **Decision.** Kept, with its uncertainty: it passes the criterion ATLAS applies to such categories and has no influence on the result.
* **Claim.** "Hadronic 1 does not meet the plain criterion; it does when template statistics are allowed for. Removing it changes μ by less than 0.01."

### 3.8 Influence of Hadronic 2 (review 8.2.3)

* **Confirmed: it drives the excess.**

| Fit | Observed μ | Observed Z | Expected Z |
|---|---|---|---|
| All | 1.97 +0.99 −0.81 | 2.81 | 1.46 |
| Without Hadronic 2 | 1.28 +1.22 −0.94 | 1.45 | 1.16 |
| Without Hadronic 1 | 1.97 +1.02 −0.83 | 2.77 | 1.44 |
| Without Leptonic | 2.84 +1.54 −1.24 | 2.67 | 0.93 |

* A likelihood-ratio test with shared nuisance parameters gives χ² = 1.1 for 2 degrees of freedom, p = 0.59. It replaces the approximate 0.95, p = 0.62.
* **Claim.** "The excess over the SM comes mainly from the highest-purity hadronic category. It is compatible with a statistical fluctuation; its cause is not established."

### 3.9 Significance and coverage (review 6, 8.3)

* **Asymptotic significance confirmed.** 158 of 60 000 background-only pseudo-experiments reach the observed test statistic: p = 0.0026 ± 0.0002, Z = 2.79 (2.77–2.82). The asymptotic values are p = 0.0025, Z = 2.81. (Part 6 printed "0.002", which is this number cut to three decimals.)
* **Coverage.** 6 000 pseudo-experiments per point, now with fluctuating auxiliary measurements:

| True μ | Coverage, nominal 68.3% (±0.6) | Coverage, nominal 95% (±0.3) | Pull width | Median μ̂ |
|---|---|---|---|---|
| 0.5 | 66.0% | 93.8% | 1.04 | 0.48 |
| 1 | 66.9% | 94.2% | 1.03 | 0.98 |
| 2 | 69.0% | 95.0% | 1.00 | 1.99 |
| 3 | 67.9% | 94.9% | 1.01 | 2.96 |

* **SM compatibility:** p = 0.24 from pseudo-experiments (asymptotic 0.22). 13% of SM pseudo-experiments give μ̂ ≥ 1.97.
* **Open.** These ensembles assume the background model is right.
* **Claim.** "Coverage is within about two percentage points of nominal." The statement "10% too narrow" is withdrawn.

### 3.10 Independence of training, optimisation and evaluation (review 3, 4, 7.4.3, 8.3)

* **Confirmed.** The working point, threshold and boundaries were chosen on the samples that give the quoted expected sensitivity. Training independence and blinding are satisfied.
* **Bootstrap** (1 000 resamplings): boundaries 0.40 [0.36, 0.52] and 0.76 [0.76, 0.82]; expected δμ 0.774 → 0.782 after correction. The 70% working point is chosen in 97% of resamplings.
* **Nested split** (40 repetitions, new BDT each time, 60% training, 20% optimisation, 20% test, the scheme of the ATLAS analysis): δμ = 0.768 on the optimisation sample, **0.788 on the independent test sample**; difference 0.020 ± 0.004.
* **Decision.** The selection is kept. The gain of the BDT and categories over the top selection (0.96) survives on independent events.
* **Claim.** "The expected uncertainty is optimistic by about 0.01–0.02. The observed result is not affected by this, because the signal window was blinded."

### 3.11 Blinding and chronology (review 6)

* **Confirmed with one qualification.** Git records the frozen analysis (`2c78ce0`, 6 December, 21:26) before the unblinded one (`43bb2da`, 21:34). All 164 frozen cells were identical after unblinding.
* The isolation comparison in Part 1 used total event counts, including events between 120 and 130 GeV. These totals do not show the spectrum there.
* **Claim.** "The mass spectrum between 120 and 130 GeV was blinded", not "all signal-window information was excluded".

### 3.12 Systematic uncertainties (review 5, 8.3)

| Source | Assigned | Published ATLAS value | Origin of our value |
|---|---|---|---|
| Luminosity | 3.2% | 3.2% (PRD 98, Section 7.2) | reproduced |
| Photon energy scale | 0.3% on the peak | 0.21–0.36% (Section 7.1) | consistent |
| Photon energy resolution | 15% on σ_m | 6–13% (Section 7.1) | assumed, larger |
| Photon identification and isolation | 2% | 1.6% ⊕ 0.8% ⊕ 0.1% = 1.8% (Section 7.2) | assumed, close |
| Trigger | 1% | 0.4% (Section 7.2) | assumed, larger |
| Heavy flavour in ggF, VBF, WH | 100% | 100% on ggF, VBF **and VH** (Section 7.3) | adapted: ZH not included |
| Jet energy scale | ±3% on jet p_T | no single number | assumed, then propagated through selection and BDT |
| b-tagging | 4–5% on ttH (difference of two released scale factors) | ~3% on the efficiency (Section 7.2) | proxy |

* **b-tagging scale factors.** The documentation calls `ScaleFactor_FTAG` the improved replacement of `ScaleFactor_BTAG`. Both are for the continuous working point, so one factor is valid for all four working points. Their difference is not a calibrated uncertainty.
* **Training events in the variations.** Repeated with events unseen by the BDT and with recomputed missing transverse momentum: JES on ttH 4.1 / 0.7 / 0.7% (was 3.3 / 1.4 / 0.7%); b-tagging −4.1 / −5.1 / −4.1% (was −4.5 / −5.4 / −4.1%). μ changes by ≤ 0.001.
* **Jet energy resolution.** The variations in the files change the ttH yield by ≤ 0.8% and other Higgs modes by ≤ 7%. No effect on μ.
* **Simulated VBF in Leptonic: 0 events.** Adding its statistical limit (+0.008 events) changes μ by 0.001.
* **Statistical/systematic split.** Nuisance parameters at their nominal values: +0.94 −0.81 and +0.32 −0.13. At their best-fit values (the ATLAS convention): +0.92 −0.78 and +0.38 −0.24. Both are approximate.
* **Open.** Lepton efficiencies, pile-up and light-jet mistagging have no uncertainty of their own.
* **Claim.** "Statistics-limited within the adopted uncertainty model; this does not show that the omitted or approximated effects are negligible."

### 3.13 Isolation, trigger and absolute normalisation (review 1, 8.3)

* **Isolation flags identified.** `isTightIso` equals E_T^cone40 < 0.022 p_T + 2.45 GeV and p_T^cone20 < 0.05 p_T for 99.999% of 134 350 photons. `isLooseIso` has the same 5% track cut, as in PRD 98, Section 5.1. Its calorimeter part uses a variable that is not released and cannot be tested.
* **Trigger.** ATLAS: 35 and 25 GeV thresholds, >99% efficient after the selection (Section 3). Our cuts imply 36.75 and 26.25 GeV. The decision is not stored, so the efficiency in the released data cannot be measured.
* **Normalisation closure.** The Sherpa γγ simulation predicts 246 600 events. Data × the ATLAS purity (78.7%) give 245 600.
* **Open.** After the photon selection our ttH efficiency is 33.0%; ATLAS has 39.1% (Table 5) and selects 332 030 events, against our 312 029. In the ttH categories it is 15.3% against 18.9% (sum of the five categories). The released photon reconstruction and flags differ from the 2018 analysis, and the difference is not resolved. If the true efficiency were higher, μ would be *lower*.
* **Luminosity.** The Open Data pages quote 3.24 + 33.40 = 36.64 fb⁻¹. Using it gives μ = 1.94.

### 3.14 Background function and signal shape (review 1, 5)

* The inclusive exponential (χ²/ndf = 154.7/43) is inadequate, as stated; no conclusion depends on it.

| Change in the final fit | Observed μ | Observed Z |
|---|---|---|
| Nominal | 1.97 +0.99 −0.81 | 2.81 |
| Power law in Leptonic (as in ATLAS, Table 29) | 1.99 +1.00 −0.82 | 2.84 |
| Power law everywhere | 2.02 +1.00 −0.82 | 2.88 |
| Curvature free in Hadronic 1 | 2.03 +1.01 −0.83 | 2.85 |
| Curvature free everywhere | 2.20 +1.05 −0.85 | 3.03 |
| Full simulated signal shape, with tails | 2.03 +0.99 −0.81 | 2.93 |

* **Decision.** The exponential and the Gaussian stay nominal. The variations shift μ by at most +0.23, a quarter of its uncertainty. That one of them crosses 3σ is **not** to be quoted as evidence: it was one of many post-unblinding checks, and its expected sensitivity is worse (1.36σ).

### 3.15 Yields and the sensitivity table (review 7.4, 8.1, 8.3)

* Five kinds of "yield" are now separated (`results/event_counts.csv`). ttH: 6.36 expected in the full range, 6.14 in the Gaussian core, 5.86 in the window 122.1–128.2 GeV, 12.1 fitted. The same window is used at every stage and in every category.
* ttH share in the window after the top selection: 56% (hadronic) and 95% (leptonic) of the *Higgs* events, but 3.7% and 39% of *all* events.
* Steps 1–4 are counting estimates with known background; step 5 is the fit with a floating background. All are for the final configuration: 15.84, 0.958, 0.793, 0.774, 0.773 (0.800 with systematic uncertainties).
* Older values (18.98 with tight isolation; 0.781 with the corrected tHjb) belong to other configurations and are not mixed in.

### 3.16 Wording (review 7.1, 7.2, 8.1, 8.2)

Adopted in the manuscript: y_t is the tree-level, mass-based definition with m_t = 172.57 ± 0.29 GeV (PDG 2024); a real, scalar coupling modifier; B(γγ) fixed stated with every headline coupling; |κ_t| rather than κ_t; "nominal-equivalent fitted yield"; detector-level distributions, not unfolded cross sections.

## 4. Comparison with ATLAS

| | This analysis | ATLAS 36.1 fb⁻¹ [1] | ATLAS 139 fb⁻¹ [2] |
|---|---|---|---|
| Measured modes | ttH (tH fixed) | ttH + tH | ttH (others fixed) |
| Expected significance | 1.46σ | 1.8σ (Table 7) | 4.4σ |
| Observed significance | 2.81σ | 1.0σ (Table 7) | 5.2σ |
| Signal strength | 1.97 +0.99 −0.81 | 0.5 +0.6 −0.6 (Section 8.2.2) | 1.43 +0.33 −0.31 (stat) +0.21 −0.15 (sys) |
| σ×B | 2.27 +1.11 −0.93 fb | – | 1.64 +0.38 −0.36 (stat) +0.17 −0.14 (sys) fb |
| ttH efficiency, two photons / ttH categories | 33.0% / 15.3% | 39.1% / 18.9% (Table 5) | – |
| S90 / B90 | 7.4 / 25.7 | 7.7 / 24.9 (five ttH categories, Table 27) | – |

[1] Phys. Rev. D 98 (2018) 052005. [2] Phys. Rev. Lett. 125 (2020) 061802. S90 counts all Higgs modes.

* The expected signal and background agree with ATLAS at the same luminosity, so the analysis performs as it should.
* **The observed values differ: 1.97 against 0.5.** The two analyses use largely the same collisions, so the results are not independent, and the difference cannot be judged by adding their uncertainties in quadrature. They select different events (other reconstruction, categories and BDT), and each category holds only a few events. This comparison must be in the report. It is a further reason not to read the excess as a physical effect.

## 5. Unresolved limitations

1. ttH efficiency 33% against 39% published, after the photon selection (3.13).
2. The photon control region does not represent the leptonic background; no ttγγ simulation is released.
3. Several systematic sizes are assumptions (3.12).
4. κ_t-dependent acceptance of tH is not modelled (3.5).
5. The tHjb metadata error is not confirmed by ATLAS (3.1).
