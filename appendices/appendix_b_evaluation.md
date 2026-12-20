# Appendix B: Evaluation, Verification, and Reflection

## 1. Independent Verification Strategy

The submitted report was rendered locally on the real (private) SPSS data on 20 December 2026. The public repository holds only synthetic data, which give different estimates, so each check below names its data source.

### Synthetic reproducibility checks (public data)

A separate Python calculation used the synthetic CSV to count events, sum follow-up and multiply the conditional survival probabilities at each death time. The estimates agree with a synthetic render of the report after rounding.

| Measure | Recalculated | Report |
|---|---:|---:|
| Patients | 1,207 | 1,207 |
| Deaths | 72 | 72 |
| Person-months | 57,543.24 | 57,543.2 |
| Survival at 60 months | 93.85% | 93.9% |
| Survival at 120 months | 81.63% | 81.6% |

**A conclusion that depended on the dataset.** The first draft described nodal burden as an independent predictor. A review of the synthetic render found that the synthetic model gave an adjusted HR of only 1.38 (95% CI 0.96–1.98, p = 0.081), so the revised draft called the association uncertain. On the real data, however, the association is significant: aHR 1.53 (95% CI 1.15–2.04, p = 0.004). The final interpretation therefore reports nodal burden as independently associated with mortality, and the sentence is written so that it follows the p-value of whichever data are rendered. The interaction claim was removed because the published scripts did not show the comparisons.

### Real data (SPSS) checks

These checks were first recorded by the group and then re-run on the real file for the final render (20 December 2026). Every value below matches the submitted HTML. The primary Cox model was also refitted independently, with separately written code in another group member's AI session, and gave the same estimates (aHR 3.361 per unit of log size, 1.529 per unit of log(nodes + 1), C = 0.764). The R script checks event coding and recomputes survival estimates. Its zero difference applies to exponentiated coefficients from the same fitted model. This checks extraction, but cannot establish that the model specification or interpretation is correct.

| Verification Check | Independent Method | Source Result | Status |
|---|---|---|---|
| **Raw SPSS value labels** | Inspected `attr(x, "labels")` on `status`, `er`, `pr`, `ln_yesno` prior to factor conversion | `status`: `0 = Censored`, `1 = Died`; `er`/`pr`: `0 = Negative`, `1 = Positive`; `ln_yesno`: `0 = No`, `1 = Yes` | **PASS** |
| **Event indicator integrity** | `stopifnot(identical(as.integer(status_fac == "Died"), as.integer(as.numeric(status))))` | Identical across all 1,207 rows (72 events, 1,135 censored) | **PASS** |
| **Cohort totals & follow-up** | Direct `sum(time)`, `median(time)`, and reverse-KM `survfit(Surv(time, event == 0) ~ 1)` | 56,676.47 person-months; crude median 42.97 mo (IQR 22.55–65.58); reverse-KM 45.93 mo (95% CI: 43.10–47.87) | **PASS** |
| **KM survival & log-rank tests** | Re-computed `survfit()` at 12, 36, 60, 84, 120 mo and `pchisq(survdiff()$chisq, df, lower.tail = FALSE)` | 60-mo survival = 91.85% (89.78–93.96%); 120-mo = 86.08% (82.29–90.04%); median NR; `ln_yesno` p = 6.38×10⁻⁵; `pathscat` p = 6.84×10⁻⁸ | **PASS** |
| **Cox PH aHR & 95% CI** | Manual `exp(coef(fit))` and `exp(coef ± 1.96 × sqrt(diag(vcov)))` vs `summary(fit)$conf.int` | Max absolute difference = `0` (`< 1e-10`); `log(pathsize)` aHR = 3.361 (2.041–5.534); `log1p(lnpos)` aHR = 1.529 (1.145–2.041); C = 0.764; global PH p = 0.577 | **PASS** |

## 2. Errors and corrections

The following findings refer to the real data, which the submitted report uses. The public synthetic sample has different follow-up and event patterns.

| # | Issue Detected | Root Cause / Risk | Resolution Applied |
|---|---|---|---|
| 1 | **Partial SPSS value labels on `histgrad`** | Only code `4 = "Unknown"` carried a label; `1, 2, 3` lacked text labels. Naive `haven::as_factor()` leaves raw `"1"`, `"2"`, `"3"` strings mixed with `"Unknown"`. | Explicitly recoded numeric values `1, 2, 3, NA` to labelled R factors `Grade 1`, `Grade 2`, `Grade 3`, `Unknown` and verified cross-tabulation against raw numeric values. |
| 2 | **Unused SPSS labels (`0 cm`, `Unknown` code `2`)** | `pathscat` defines `0 = "0 cm"` (0 rows), and `er`/`pr` define `2 = "Unknown"` (0 rows). All missing ER/PR values were system-missing `NA` (338 and 356 rows, respectively). | Audited `pathsize == 0` (none found) and recoded system-missing `NA` in `er`, `pr`, and `histgrad` explicitly so sensitivity vs primary models are transparent. |
| 3 | **Severe ER–PR collinearity (`GVIF = 17.5` / `16.4`)** | 334 of 338 ER-Unknown patients (98.8%) were also PR-Unknown. Entering `er_unk` and `pr_unk` together inflated SEs (~0.91) and reversed point estimates (`ER Unknown` aHR 1.71 vs `PR Unknown` aHR 0.40). | Constructed clinically meaningful composite `hr_status` (`ER-/PR-`, `ER+ or PR+`, `Unknown`) for the primary multivariable Cox model (all GVIF ≤ 1.18, `ΔAIC = −3.9`), while reporting separate ER/PR and complete-case (`n = 660`) models as sensitivity checks. |
| 4 | **Nonlinearity in `lnpos` and `pathsize` (plus borderline `age`)** | Martingale/spline checks revealed diminishing marginal hazard at extreme node counts (`lnpos` quadratic LRT p = 0.0032) and tumor sizes (`pathsize` spline LRT p = 0.045; `log()` `ΔAIC = −5.27`), plus borderline U-shaped `age` (p = 0.050). | Applied `log(pathsize)` and `log1p(lnpos)` in the primary model (`AIC = 794.15`, C = 0.764 vs 805.51, C = 0.749 in untransformed model); evaluated `splines::ns(age, 3)` in sensitivity analysis (`C = 0.778`, LRT p = 0.055). |
| 5 | **ID gaps and status-block ordering** | 59 integers absent in `1–1266`; all 72 deaths occurred inside ID block `1101–1250`, possibly reflecting post-hoc sorting or batch appending prior to anonymization. | Confirmed `id` has zero duplicates, excluded `id` from all models, and documented the ordering artifact as a data-provenance limitation. |
| 6 | **High DFBETAS leverage on `Grade 1`** | Only 2 deaths occurred among 79 Grade 1 patients (the reference category), producing `maximum absolute DFBETAS ≈ 0.65` on those two records and wide Grade 2/3 confidence intervals. | Explicitly flagged in residual diagnostics and cautioned readers against over-interpreting adjusted grade HRs. |
| 7 | **Differential follow-up by Unknown ER/PR** | Reverse-KM censoring times differed sharply across `hr_status` (p = 8.6×10⁻⁶): Unknown ER/PR patients had longer median follow-up (~50 mo vs ~41 mo), consistent with earlier diagnostic eras before routine receptor testing. | Documented under non-informative censoring assessment and study limitations as potential era-related confounding. |
| 8 | **Unavailable plotting packages (`survminer`, `ggsurvfit`)** | Not installed in the local R 4.6.1 library. | Built reusable, publication-grade `ggplot2` + `cowplot` KM/risk-table and diagnostic plot functions requiring zero extra package downloads. |

## 3. Self-assessment against Section 7

Proposed scores for group review of the revised draft. The rubric follows the lecturer's eleven criteria. The report renders cleanly on the real data.

| Criterion | Mark | Justification |
|---|---:|---|
| Objectives | 4/5 | The question, event and censoring are clear. The precise starting date needs confirmation. |
| Analysis | 12/15 | KM, log-rank, adjusted Cox and PH checks are documented. Evidence for functional form choices and sensitivity comparisons is limited. |
| Results | 13/15 | Risk tables, adjusted estimates and diagnostics are presented. The median confidence limits need explicit reporting where estimable. |
| Interpretation | 13/15 | Adjusted estimates are interpreted from their p-values and CIs on the real data (tumor size and nodal burden significant; receptor status, grade and age not), with association wording and no early-detection claim. Missing data and sparse events limit inference. |
| Summary | 5/5 | The summary gives milestone survival and a conclusion consistent with the real-data model. |
| Writing and word limit | 5/5 | The five sections follow the brief and the declared prose count is below 1,000. |
| AI environment and context | 4/5 | Software, data protection and project context are described. The original AI model version is unconfirmed. |
| Prompts and iteration | 4/5 | Five prompts connect tasks to corrections. The records are summaries and give limited detail on successive revisions. |
| Workflow architecture | 8/10 | The diagram traces the analysis and review. The timing of skill use and human checkpoints needs clarification. |
| Evaluation | 12/15 | The audit identified coding and interpretation issues. Independent checks cover selected synthetic and real estimates, and the primary Cox model was refitted independently on the real data with matching results. |
| Reproducibility | 4/5 | Names, dictionary, synthetic sample and instructions are present. The report renders cleanly. Matric numbers are in the report's author list but not yet in the README. |
| **Total** | **84/100** | **Report 52/60 · AI workflow 16/20 · Evaluation 12/15 · Reproducibility 4/5** |

## 4. Reflection

Three practical lessons emerged from pairing AI tooling with rigorous biostatistics. First, **metadata verification matters more than syntax**: trusting `haven::as_factor()` blindly would have produced garbled grade labels and silent ER–PR collinearity, whereas checking raw numeric tables immediately surfaced data structure problems. Second, **when median survival is not reached**, rigid templates mislead readers; pairing "Not Reached" with milestone survival probabilities (5-, 7-, and 10-year) and reverse-KM follow-up produces clinically actionable communication. Third, **data governance and reproducibility are complementary, not opposing goals**: investing time in a statistically faithful synthetic generator and dual-mode Quarto loader allows readers to reproduce the public analysis while protecting the original records.

AI helped generate code quickly. Human review was essential when a conclusion from one dataset appeared in the other: the nodal association was significant on the real data but not on the synthetic data. Next time, we would label every verification table with its data source and compare each sentence of the summary with the corresponding adjusted estimate before release.
