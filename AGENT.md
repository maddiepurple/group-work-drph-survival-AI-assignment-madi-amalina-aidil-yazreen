# AGENT.md: rules for AI agents in this repository

Group work: DrPH survival AI assignment (Madiihah, Amalina, Aidil, Yazreen).
Any AI assistant working in this folder must follow these rules. The plan of work is in `implementation_plan.md`.

## 1. Project

- **Task:** Kaplan–Meier, log-rank and Cox proportional hazards analysis of a breast cancer cohort, written as a Quarto report under the **RREAAAPP** steps (Reason, Read, Explore, Assumptions, Analyze, Assessment, Presentation, Publish).
- **Data:** `Breast cancer survival_AAA.sav`: 1,207 patients, 11 variables, 72 deaths. It is **private** and is not in this repository.
- **Public stand-in:** `data/breast_cancer_synthetic.csv`: synthetic, same structure, no real records.
- **Deadline:** 20 December 2026, 4:00 pm (MYT).

## 2. Human in the loop

1. **One step at a time.** Finish one RREAAAPP step, show the key output, then **stop and wait** for a group member to say "continue".
2. **Ask, don't assume.** Ask the group before choosing anything that changes the results: time origin, handling of missing data, model variables, removing patients, or wording of conclusions.
3. **Never push without a yes.** Creating a repository, pushing, or changing what is public needs a group member's explicit OK each time.
4. **Report honestly.** If code fails or a check does not pass, say so and show the output. Never invent numbers.

## 3. Locked decisions (change only if the group agrees)

| Decision | Choice |
|---|---|
| Outcome | `Surv(time, status)`: `time` in months; `status` 1 = died, 0 = censored (right censoring) |
| Time origin | As supplied in the file. Not confirmed whether it is diagnosis or cohort entry, and say so |
| ID | `id` is never used as a predictor. Note that all deaths have IDs 1101–1250 (file ordering) |
| Missing grade, ER, PR | Kept as an "Unknown" level, so no patient is lost; complete-case model as sensitivity |
| ER and PR | Combined into `hr_status` (ER-/PR-, ER+ or PR+, Unknown), because unknown ER and PR overlap almost completely |
| Paired variables | Never put both of a pair in one model: `pathsize` or `pathscat`; `lnpos` or `ln_yesno` |
| Primary Cox model | `age + log(pathsize) + log1p(lnpos) + histgrad (with Unknown) + hr_status` |
| Sensitivity models | Standard form (size in cm, nodes yes/no, separate ER and PR); complete case; spline for age `ns(age, 3)` |
| Significance | Two-sided, α = 0.05; always give HR, 95% CI and p |

## 4. Interpretation rules

- p < 0.05 goes with a 95% CI that excludes 1. Call **only** those results significant.
- HR > 1 means a higher hazard of death. Always name the reference group.
- Say "associated with", never "caused", "increased", "driver" or "dominates" (observational data).
- A non-significant assumption test means the assumption is **not** violated.
- A concordance of about 0.7 is *moderate*, not strong.
- Prognostic factors cannot show that screening or earlier detection improves survival.
- If median survival is not reached, say so and give 5-year (and 10-year) survival with 95% CI.
- Check every number in the text against the R output.

## 5. Data protection (always)

- Never commit or upload `*.sav` files, and never paste real data rows into chat.
- Only `data/breast_cancer_synthetic.csv` may be public.
- Before every push:
  - check that `git ls-files` lists no real data;
  - search the files for passwords, tokens, emails and personal file paths.
- Never put credentials in any file.

## 6. Environment

- **R** ≥ 4.2 and **Quarto** ≥ 1.4.
- **Packages:** `haven`, `tidyverse`, `janitor`, `survival`, `broom`, `car`, `splines`, `gtsummary`, `gt`, `cowplot`, `scales`, `readr`.
- **Do not install** other packages without asking.
- **Paths:** use relative paths from this folder; never `setwd()`.

## 7. Files

```text
.
├── AGENT.md                              # these rules
├── implementation_plan.md                # plan, checklist and status
├── README.md                             # members, data, how to reproduce
├── REVIEW.md                             # group review notes before submission
├── breast_cancer_survival_report.qmd     # report source (synthetic by default; -P use_synthetic:false for real data)
├── appendices/                           # Appendix A (+ prompt transcripts), Appendix B
├── data/                                 # synthetic CSV + data dictionary
├── scripts/                              # synthetic data generator, independent verification
└── skills/                               # RREAAAPP skill file
```
