# Recommendation Memo

## Executive Summary

The treatment campaign significantly improved paid conversion rate from 3.17% to 6.99%. The one-tailed two-proportion z-test produced a p-value of 0.00057, which is below the 0.05 significance threshold.

Despite the conversion lift, I would not roll this out to everyone yet. The treatment also increased support ticket rate from 14.72% to 24.76%, introduced refund requests, and reduced average revenue per converted user from 1,630.10 to 770.41.

Final recommendation: continue testing, with a targeted rollout only for stronger-performing segments after support and revenue-quality issues are addressed.

## Business Problem Summary

Leadership needs to decide whether the new campaign should be launched to all users, limited to selected segments, or kept in testing. The decision affects new users, product onboarding, customer support workload, and revenue quality.

The metric expected to improve is paid conversion rate. The risks to monitor are refund rate, support ticket rate, revenue per converted user, engagement, days to convert, and segment-level declines. A recommendation should be based on the experiment comparison, the hypothesis test result, and guardrail performance, not conversion lift alone.

## North Star Metric

North Star metric: paid conversion rate.

This metric best represents the campaign objective because the business wants more users to become paying subscribers. Supporting metrics such as landing page visit rate, trial start rate, onboarding completion, engagement, revenue, refunds, and support tickets help explain why conversion moved and whether the improvement is healthy.

Optimizing paid conversion blindly could attract lower-quality conversions, increase refunds, overload support, or reduce long-term retention.

## KPI Tree Explanation

The KPI tree breaks paid conversion rate into three primary drivers:

- Activation funnel: landing page visits, trial starts, and onboarding completion.
- Monetization quality: ARPU, revenue per converted user, and plan mix.
- User experience: engagement score, days to convert, and support ticket rate.

Guardrails include refund rate, support ticket rate, days to convert, revenue quality, segment-level decline, and engagement score.

## Experiment Result Summary

The analysis uses all 1,408 experiment rows: 693 Control rows and 715 Treatment rows.

| Metric | Control | Treatment | Direction |
|---|---:|---:|---|
| Paid conversion rate | 3.17% | 6.99% | Improved |
| Landing page visit rate | 63.64% | 72.59% | Improved |
| Trial start rate | 25.11% | 29.09% | Improved |
| Onboarding completion rate | 15.58% | 21.26% | Improved |
| ARPU | 51.75 | 53.88 | Slightly improved |
| Revenue per converted user | 1,630.10 | 770.41 | Declined |
| Support ticket rate | 14.72% | 24.76% | Worsened |
| Average engagement score | 57.03 | 62.93 | Improved |
| Average days to convert | 8.86 | 6.40 | Improved |

## Hypothesis Test Interpretation

The statistical test rejects the null hypothesis. Treatment users converted at a significantly higher rate than Control users. This supports the idea that the new onboarding campaign improves activation into paid subscription.

## Guardrail Analysis

- Refund risk: Control had 0.00% refund rate while Treatment had 0.42%.
- Support risk: Treatment increased support ticket rate by 10.04 percentage points.
- Revenue quality risk: Treatment converted more users but at much lower average revenue per converted user.
- Speed and engagement: Treatment users converted faster and had higher engagement scores.

The treatment has real upside, but the guardrails say the launch quality is not ready for a full rollout yet.

## Segment-Level Insight

- Free plan users performed especially well: conversion increased from 3.05% to 9.24%.
- Referral traffic performed well: conversion increased from 2.47% to 10.99%.
- Social traffic declined from 7.69% to 6.02%.
- Unknown device and Unknown traffic segments were small but showed weaker or unstable results.
- Premium ARPU improved, while Basic ARPU declined sharply.

## Final Recommendation

Continue testing and launch only for selected segments after fixes.

Recommended near-term action:

- Pilot the treatment for Free plan and Referral users.
- Do not fully launch to Social traffic yet.
- Investigate why support tickets increased before scaling the campaign.
- Review revenue quality and plan mix before scaling.
- Add follow-up tracking for retention, refunds, and support reasons.

## Risks and Limitations

- The dataset measures early 30-day outcomes only.
- Duplicate user IDs were flagged for review and retained in the full-row analysis.
- Some device type and traffic source values were missing and filled as `Unknown`.
- Engagement score had missing values and was averaged using available records.
- Revenue outliers were flagged but retained because they may represent valid high-value users.

## Next Steps

- Run a follow-up test with support ticket reason codes.
- Monitor 60-day or 90-day retention and churn.
- Compare revenue quality by plan type.
- Improve campaign messaging where support tickets increased.
- Validate the campaign separately for Social traffic before rollout.
