# A/B Testing: Conversion Rate Analysis & Experiment Validation

## 1. Business Objective

Evaluate whether a new variant (Group B) improves conversion rates compared with the existing version (Group A) and determine whether the results justify a rollout.

## 2. Executive Summary

Analysis of **114,933 users** revealed that Group B achieved a **12.14% relative conversion lift**. However, a statistically significant Sample Ratio Mismatch (SRM) raised concerns about experiment validity.

**Decision:** Investigate the allocation imbalance before launching Group B. If the improvement is confirmed through a valid experiment, proceed with a controlled rollout.

## 3. Key Findings

### 3.1. Group B demonstrates conversion growth potential

| Metric | Group A | Group B |
|---|---:|---:|
| Users | 58,583 | 56,350 |
| Conversions | 5,329 | 5,748 |
| Conversion Rate | 9.10% | 10.20% |

![Overall Conversion Rate by Group](images/conversion_rate_comparison.png)

- **Relative lift:** +12.14%
- **Absolute improvement:** +1.10 percentage points
- **95% confidence interval:** +0.76 to +1.45 percentage points (the entire confidence interval is above zero)
- **p-value:** 2.293e-10

If replicated in a valid experiment, the observed improvement translates into approximately **11 additional conversions per 1,000 visitors**, presenting a meaningful opportunity to improve customer acquisition.

### 3.2. Group B outperforms Group A on most observed dates

![Daily Conversion Rate by Experiment Group](images/daily_conversion_rate_trend.png)

Group B generally maintained higher daily conversion rates, suggesting that its observed advantage was not driven by a single day's performance. Further analysis should verify consistency across weekdays, weekends, and traffic segments, including investigating the gap in observed dates.

### 3.3. Experiment integrity remains a launch risk

The observed user allocation differed significantly from the expected 50/50 split.

| Group | Expected Allocation | Actual Allocation |
|---|---:|---:|
| A | 50% | 50.97% |
| B | 50% | 49.03% |

**SRM p-value:** 4.498e-11

Although Group B demonstrated a statistically significant conversion advantage under the test's assumptions, potential assignment or tracking issues prevent a confident causal conclusion.

## 4. Business Recommendations

| Priority | Recommended Action | Business Value |
|---|---|---|
| 1 | Investigate randomization, tracking, and user eligibility | Ensure reliable experiment results |
| 2 | Resolve the SRM and validate the observed lift | Reduce the risk of an incorrect launch decision |
| 3 | Introduce a controlled rollout if results are confirmed | Capture incremental conversions while managing risk |
| 4 | Monitor revenue per customer, order value, and refund rates | Ensure conversion growth translates into business value |

For a valid follow-up experiment, define the primary metric, sample size, allocation checks, and stopping rule in advance. Inspect assignment and exposure logs, investigate the date gap, and treat unplanned segment-level comparisons as exploratory. Evaluate conversion lift and business guardrails only after experiment integrity is established.

## 5. Analytical Approach

- **Data Quality:** Validated user uniqueness, missing values, group assignments, and conversion indicators.
- **Experiment Validation:** Chi-square goodness-of-fit test for Sample Ratio Mismatch.
- **Statistical Inference:** Two-proportion z-test, relative lift, and 95% confidence interval.
- **Exploratory Analysis:** Conversion performance and daily trends.
- **Decision Support:** Translated statistical findings into actionable, risk-aware business recommendations.

**Tools:** Python, Pandas, NumPy, SciPy, Statsmodels, Matplotlib, Seaborn, Google Colab.

**Resources:** [Full Analysis Notebook](ab_testing_conversion_analysis.ipynb) · [Data Source](https://www.datacamp.com/datalab/templates/recipe-python-analyze-ab-test-results)
