# Coworking Free-Trial Conversion Analysis

Which trial users become paying members, and what behavior during the free trial signals it? This project analyzes a coworking space's free-trial funnel — application, visits, access logs, and payment — to find behavioral patterns linked to paid conversion and to segment users for targeted follow-up.

Team project, Codeit Sprint Data Analyst course (intermediate project 2), December 2026.

## Problem

The operator offers a free trial, but only some trial users convert to paid membership. The team asked which observable behaviors during the trial — revisiting, stay duration, first-visit timing and weekday, main usage time band, and number of locations used — are associated with conversion, and whether those behaviors can identify users who are unlikely to convert so the operator can intervene.

## Data

Five tables covering May 2021 to December 2023: trial applications, visit records, access (entry/exit) logs, payment outcomes, and location information. After cleaning — deduplication, keeping each customer's latest application, and excluding one anomalous visit record — the analysis covers 9,624 applicants, of whom 6,534 have visit records. The modeling population is 6,148 customers with at least one valid entry-time record.

Raw data is not included in this repository.

## Approach

The team defined six hypotheses (H1–H5, with H3 split into first-visit timing and weekday), tested each with chi-square, two-proportion z, and Cochran–Armitage trend tests plus logistic regression controls, then combined the six behavioral features into 63 feature combinations and compared logistic regression and decision tree models on a 60/20/20 train/validation/test split.

### My part: H1 — revisiting and conversion

I tested whether customers who visited on two or more distinct days converted at a higher rate than one-day visitors.

- Repeat visitors (3,152 customers) converted at **44.10%**, versus **32.85%** for one-day visitors (3,044 customers) — a gap of **11.25 percentage points** (χ² = 82.677, p < 0.001).
- The gap held after controlling for whether the customer visited on the last trial day: repeat visitors' odds of payment were about **1.25×** those of one-day visitors.
- I also examined the visit journey funnel and cohort patterns to check the result was not an artifact of a single period.

### My part: model validation and customer segmentation

After the team combined H1–H5 into machine learning models, I validated the selected decision tree model and turned its top splits into customer segments.

- The selected tree (model 22, using visit count, stay-duration group, and days to first visit) reached a validation ROC-AUC of **0.6421** and a test ROC-AUC of **0.6254**. The bottom 10% of test customers by predicted payment probability converted at only **20.33%**, against a 38.70% overall rate, so the score does concentrate likely non-payers.
- Segmenting all 6,148 modeling customers by the tree's first two questions gives four behavioral types:

| Segment | Definition | Conversion rate |
|---|---|---|
| S1 Early single-visit | 1 visit record, first visit D+0–1 | 28.69% (lowest; 35.16% of all non-payers) |
| S2 Late single-visit | 1 visit record, first visit D+2–3 | — |
| S3 Short-stay repeat | 2+ visit records, daily stay at/below median | 54.42% (highest) |
| S4 Long-stay repeat | 2+ visit records, daily stay above median | 37.47% (largest group) |

The counterintuitive finding is S4: customers who stayed longest per day converted below average, while short, repeated visits (S3) converted best. Staying long looks less like engagement and more like extracting full value from the free trial.

## Team-wide findings

- **H2:** Within each visit-day group, longer average daily stays meant *lower* conversion (shortest-quartile minus longest-quartile gaps of 8.66, 24.51, and 39.57 percentage points for 1-day, 2-day, and 3+-day visitors).
- **H3-1:** Earlier first visits raised revisit rates but not conversion; conversion actually rose with later first visits (36.92% at D+0 to 44.42% at D+3).
- **H3-2:** Weekday first visits converted 5.27 percentage points higher than weekend ones, driven by Saturday first visits (31.57% vs 40.18% for Sunday).
- **H4:** Evening-dominant users converted highest (50.51%; odds ratio 1.77 vs afternoon users after controlling for visit days), despite the shortest stays.
- **H5:** Multi-location users converted 10.22 percentage points higher than single-location users (48.99% vs 38.77%).

## Recommendations

- **S1 (early single-visit)** is the biggest intervention target: the lowest conversion rate and over a third of all non-payers. Prompting a second visit during the trial is the obvious experiment to run.
- **S4 (long-stay repeat)** needs diagnosis before intervention — these users already use the space heavily without paying, so the barrier is probably price or need, not awareness.
- Saturday first visits deserve a weekday-experience nudge: Saturday starters who also revisited on a weekday converted at 42.31%, versus 27.27% for weekend-only revisits.

## Limitations

Payment timing is unobserved, so behavior and payment order cannot be established; all results are associations, not causal effects. Hypotheses were refined after exploratory analysis on the same data, so test results should be read as exploratory. Entry times are missing for 555 visit records concentrated in May–June 2021 at locations 1–4, which biases time-band analysis. The model's test AUC (0.6254) is modest — useful for prioritizing outreach, not for individual prediction.

## Repository structure

```
notebooks/01_trial_conversion_analysis.ipynb   My part: preprocessing, H1 test, model validation, segmentation
notebooks/team_full_notebook.ipynb             Full team notebook (all hypotheses and models)
reports/     Segment report slides
images/      Key charts
```

## Tools

Python (pandas, NumPy, SciPy, scikit-learn), statistical hypothesis testing, logistic regression, decision trees.
