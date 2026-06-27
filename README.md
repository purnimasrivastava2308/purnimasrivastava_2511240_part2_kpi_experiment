# Part 2: KPI Experiment Analysis

## Business Context

A subscription-based digital product company tested a new onboarding and activation campaign. The question is simple: does the new experience create better customers, or does it only create more short-term conversions? Users were split into two groups:

- Control: existing onboarding experience.
- Treatment: new campaign experience.

The decision is whether leadership should launch the treatment to all users, launch it only for selected segments, or keep testing. This affects new users, the support team, revenue quality, and the product onboarding experience.

## Business Problem Statement

The company needs to decide whether the new onboarding and activation campaign should replace the existing onboarding experience, be launched only to selected segments, or remain in testing. This decision impacts new users who experience onboarding, the product team responsible for activation, the support team handling customer issues, and leadership teams that care about subscription growth and revenue quality.

The main metric that should improve is paid conversion rate, because the campaign is meant to turn more new users into paying subscribers. At the same time, the business must monitor risks such as higher refund requests, increased support tickets, slower or lower-quality conversions, weaker revenue per converted user, and segment-level declines.

Before making a recommendation, the evidence needed includes a Control vs Treatment comparison, a statistical test on paid conversion rate, segment-level performance, and guardrail checks for refund rate, support ticket rate, engagement, days to convert, and revenue quality.

## Dataset Description

- Source workbook: `data/campaign_experiment_data.xlsx`
- Raw rows: 1,408
- Analysis rows used: 1,408
- Control rows: 693
- Treatment rows: 715
- Main fields include experiment group, region, device type, traffic source, plan type, activation events, paid conversion, revenue, support tickets, refunds, days to convert, and engagement score.

## North Star Metric

Selected North Star metric: paid conversion rate.

Paid conversion rate is the main success metric because the campaign objective is to turn more new users into paying subscribers. It connects directly to subscription growth and revenue.

Other metrics are supporting or guardrail metrics:

- Landing page visit rate, trial start rate, and onboarding completion explain funnel movement.
- ARPU and revenue per converted user explain revenue quality.
- Refund rate and support ticket rate protect customer experience.
- Engagement score and days to convert show whether users are adopting the product smoothly.

If paid conversion is optimized blindly, the company could end up buying trouble: more low-quality conversions, more refunds, more support tickets, or weaker retention.

## KPI Tree Summary

The KPI tree is saved as `outputs/kpi_tree.png` and previewed in `screenshots/kpi_tree_preview.png`.

It breaks the North Star metric into:

- Activation funnel: landing page visits, trial starts, onboarding completion.
- Monetization quality: ARPU, revenue per converted user, plan mix.
- User experience: engagement score, days to convert, support ticket rate.

Guardrails include refund rate, support ticket rate, days to convert, revenue quality, segment-level decline, and engagement score.

## Experiment Analysis Approach

The analysis workbook is `analysis/experiment_analysis.xlsx`.

Checks performed:

- Missing values were reviewed.
- Group counts were checked on the full experiment dataset.
- 8 duplicate user IDs were found and flagged for review; they were not removed from the experiment summary because the required group counts use all rows.
- Binary fields were checked for invalid values; no invalid binary values were found.
- Positive revenue outliers were flagged using the IQR method; 4 outliers were identified and retained.
- Segment distribution was compared across Control and Treatment.
- Missing `device_type` and `traffic_source` were filled as `Unknown`.
- Missing engagement values were retained and excluded from average calculations by default.
- Missing days to convert were expected for non-converted users.

## Hypothesis Test Summary

Primary hypothesis test: one-tailed two-proportion z-test on paid conversion rate.

| Group | Converted Users | Total Users | Conversion Rate |
|---|---:|---:|---:|
| Control | 22 | 693 | 3.17% |
| Treatment | 50 | 715 | 6.99% |

Results:

- Absolute lift: 3.82 percentage points.
- Relative lift: 120.28%.
- Z statistic: 3.2519.
- P-value: 0.00057.
- Decision: reject the null hypothesis; treatment significantly improves paid conversion.

Detailed notes are in `analysis/hypothesis_test_notes.md`.

## Guardrail Metrics Considered

- Refund rate: worsened from 0.00% to 0.42%.
- Support ticket rate: worsened from 14.72% to 24.76%.
- Average days to convert: improved from 8.86 to 6.40 days.
- Engagement score: improved from 57.03 to 62.93.
- Revenue quality: average revenue per converted user declined from 1,630.10 to 770.41.
- Segment-level decline: Social traffic conversion declined from 7.69% to 6.02%.

## Final Recommendation

Recommendation: continue testing and launch only for selected stronger segments after the guardrail issues are understood.

The treatment clearly improves paid conversion, but support tickets increased, refund requests appeared, and revenue per converted user declined. A limited rollout to stronger segments such as Free plan users and Referral traffic is safer than a full launch right now.

## Output Files

- `analysis/experiment_analysis.xlsx`
- `analysis/hypothesis_test_notes.md`
- `outputs/kpi_tree.png`
- `outputs/experiment_summary.xlsx`
- `outputs/recommendation_memo.md`

## Assumptions and Limitations

- User ID is the unit of analysis.
- Duplicate user IDs were flagged for review but retained in the full-row experiment analysis.
- Revenue outliers were flagged but retained.
- Missing device and traffic source values were filled as `Unknown`.
- The analysis is based on 30-day early behavior and does not prove long-term retention impact.
- Segment-level findings for small groups should be treated cautiously.

## Screenshots Included

- `screenshots/summary_metrics.png`: Control vs Treatment summary table.
- `screenshots/hypothesis_test_output.png`: Test inputs and p-value evidence.
- `screenshots/kpi_tree_preview.png`: KPI tree image.

![Summary metrics](screenshots/summary_metrics.png)

![Hypothesis test output](screenshots/hypothesis_test_output.png)

![KPI tree preview](screenshots/kpi_tree_preview.png)
