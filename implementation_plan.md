# Implementation plan: group survival analysis (RREAAAPP)

Rules for AI agents are in `AGENT.md`. Each step ends with a **Human check**: a group member reviews the output and says "continue" before the next step starts.

**Status (20 Dec 2026):**

- **Done:** steps 1–7 (analysis and report drafted).
- **Open:** step 8 (final checks and submission). See the to-do list at the end.

---

## Step 1: Reason

- **Question:** What is the overall survival of this breast cancer cohort, and which clinical and pathological factors are independently associated with death?
- **Objectives:**
  1. Audit data quality.
  2. Estimate overall and group survival (KM, log-rank).
  3. Check the assumptions.
  4. Estimate adjusted hazard ratios (Cox PH).
- **Definitions:**
  - event = death (`status` = 1);
  - time = months of follow-up;
  - right censoring.
- **Human check:** confirm the question and definitions. Is time zero diagnosis or cohort entry? It is still unconfirmed.

## Step 2: Read

- Import the `.sav` (or the synthetic CSV) and clean the names.
- **Show the raw codes and labels before recoding.** Then recode:
  - status: Censored / Died;
  - nodes: No / Yes;
  - size: ≤ 2 / 2–5 / > 5 cm;
  - grade: 1–3;
  - ER and PR: Negative / Positive.
- Missing grade, ER and PR become "Unknown". Build `hr_status`, `log(pathsize)` and `log1p(lnpos)`.
- **Human check:** do the counts after recoding match the raw counts?

## Step 3: Explore

- **Data checks:**
  - duplicate IDs and ID gaps;
  - the ID pattern among deaths;
  - time ≤ 0;
  - missing data, and the overlap between unknown ER and unknown PR;
  - consistency of the paired variables.
- **Events:** deaths, censored, person-months; median follow-up (crude and reverse KM).
- **Summaries:** Table 1 by status, histograms and bar charts.
- **Human check:** are any data problems worth fixing or reporting?

## Step 4: Assumptions

| Assumption | Check |
|---|---|
| Proportional hazards | `cox.zph()` (global and per term), Schoenfeld plots, log-minus-log plots |
| Linearity | Martingale residuals; log transforms for size and nodes; `ns(age, 3)` for age |
| Collinearity | GVIF (`car::vif()`) |
| Non-informative censoring | Reverse-KM follow-up by group, including "Unknown" receptor status |

- **Human check:** do the plots agree with the tests? Is any violation handled and reported?

## Step 5: Analyze

- **Kaplan–Meier:** overall and by group. Median survival, or "not reached" with 5- and 10-year survival (95% CI). Log-rank tests.
- **Univariable Cox:** one model for each candidate predictor.
- **Primary model:** `age + log(pathsize) + log1p(lnpos) + histgrad + hr_status`.
- **Interactions:** tested by LR test (`er*pr`, `ln_yesno*pathsize`, `ln_yesno*pathscat`).
- **Sensitivity models:** standard form (size in cm, nodes yes/no, separate ER and PR); complete case; spline for age.
- **Human check:** is the model sensible? Are there enough events per coefficient (about 8 on the real data)?

## Step 6: Assessment

- **Fit:** concordance (SE), LR, Wald and score tests, AIC.
- **Residuals:** deviance residuals (outliers) and DFBETAS (influence, e.g. the 2 Grade 1 deaths).
- **Independent check:** `scripts/verify_results.R` re-computes the coding, KM, log-rank and HR/CI by hand.
- **Human check:** do the verified numbers match the report?

## Step 7: Presentation

- **Report:** Objectives, Analysis, Results, Interpretation, Summary; at most 1,000 words, with the count stated.
- **Tables and figures:**
  - Table 1;
  - KM curves with number at risk;
  - the Cox table (crude and adjusted HR, 95% CI, reference groups);
  - the PH table and plots;
  - diagnostics.
- **Appendices:** Appendix A (AI workflow, plus prompt transcripts) and Appendix B (evaluation against the Section 7 rubric).
- **Human check:** read every sentence against the tables, following the interpretation rules in `AGENT.md`.

## Step 8: Publish

- **Render:** `quarto render breast_cancer_survival_report.qmd` must run without errors.
- **Security check:** no `.sav` in `git ls-files`; no secrets or personal paths.
- **Push** to `maddiepurple/group-work-drph-survival-AI-assignment-madi-amalina-aidil-yazreen`, only after a group member's OK.
- **Human check:** final read-through by all four members, then submit the URL.

---

## Verification checklist

- [ ] Report renders from the synthetic data without errors
- [ ] Report renders from the real data (local only) without errors
- [ ] 1,207 patients and 72 deaths match the raw file
- [ ] `scripts/verify_results.R` passes
- [ ] Every number in the text matches the R output
- [ ] Every "significant" claim has p < 0.05 and a CI excluding 1
- [ ] Word count rechecked after rendering (draft estimate: 870)
- [ ] No real data, secrets or personal paths in the repository

## To-do before submission (4:00 pm)

| # | Task | Who |
|---|---|---|
| 1 | **Decide which data the submitted report shows.** The draft is written for the synthetic data; for real results, render with `-P use_synthetic:false` and update the interpretation, verification and word count | Group decision |
| 2 | Render the report and add `breast_cancer_survival_report.html` (the README links to it, but it is missing) | Any member |
| 3 | Add the matric numbers to the README table (the column is empty) | Any member |
| 4 | Change the README clone command to this repository's URL | Any member |
| 5 | Agree the self-scores in Appendix B and add software citations (see `REVIEW.md`) | Group |
| 6 | Decide whether `REVIEW.md` stays public; remove it once its tasks are done | Group |
| 7 | Final read-through, then submit the repository URL | All four |
