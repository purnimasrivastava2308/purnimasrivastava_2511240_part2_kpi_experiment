# Hypothesis Test Notes

## Business Decision

Leadership needs to decide whether the new onboarding and activation campaign should replace the current onboarding experience for all users, selected segments, or continue in testing.

## Metric Tested

Primary metric: paid conversion rate.

This is the North Star metric because the campaign is intended to increase the share of new users who become paying subscribers. It connects directly to subscription growth and revenue generation.

## Hypotheses

- Null hypothesis: the treatment campaign does not improve paid conversion rate compared with the control experience.
- Alternative hypothesis: the treatment campaign improves paid conversion rate compared with the control experience.

## Test Design

- Test type: one-tailed two-proportion z-test.
- Significance level: 0.05.
- Reason for one-tailed test: the business question is whether the treatment improves paid conversion enough to justify rollout.
- Unit of analysis: experiment row.
- Group sizes used: 693 Control rows and 715 Treatment rows.
- Duplicate handling: 8 duplicate user IDs were found and flagged, but retained because the required group counts use all experiment rows.

## Test Inputs

| Group | Converted Users | Total Users | Conversion Rate |
|---|---:|---:|---:|
| Control | 22 | 693 | 3.17% |
| Treatment | 50 | 715 | 6.99% |

## Test Output

- Absolute lift: 3.82 percentage points.
- Relative lift: 120.28%.
- Z statistic: 3.2519.
- One-tailed p-value: 0.00057.

## Decision Rule

If p-value is below 0.05, reject the null hypothesis and conclude that the treatment produced a statistically significant improvement in paid conversion rate.

## Interpretation

The p-value is below 0.05, so the result provides strong evidence that the treatment improved paid conversion. However, rollout should not be decided on conversion alone because guardrail metrics show risk.

## Guardrail Interpretation

- Refund rate increased from 0.00% in Control to 0.42% in Treatment.
- Support ticket rate increased from 14.72% to 24.76%.
- Average revenue per converted user declined from 1,630.10 to 770.41.
- Average engagement improved from 57.03 to 62.93.
- Average days to convert improved from 8.86 to 6.40.

The treatment improves conversion and engagement, but the support burden and lower revenue quality mean a full launch should be delayed until these risks are investigated.
