# Assumptions and Sources

## Data sources

All analysis uses the five supplied project datasets:

- `data/pilot_data.csv`
- `data/industry_pricing_history.csv`
- `data/pre_announcement_survey.csv`
- `data/finance_forecast.csv`
- `data/wtp_segments.csv`

Financial constants are read directly from `finance_forecast.csv`: current price, proposed price, contribution margin, CAC, average remaining tenure, current subscriber base, and expected new subscribers.

## Modeling assumptions

- Churn lift is represented as a fraction, not percentage points, throughout the notebook after loading the raw industry history.
- Comparable industry events are price increases between 10% and 20%, matching the proposed 15.4% increase.
- The IPW propensity model uses `urban`, `income_bracket`, `tenure_months`, `engagement_score`, and drop-first `plan_type` dummies.
- Propensity scores are clipped to `[0.02, 0.98]` inside the IPW estimator to reduce extreme-weight instability.
- The bootstrap refits the propensity model on each resample and uses 300 iterations.
- Survey stated cancellation intent is converted to revealed cancellation with a 0.50 stated-to-revealed adjustment.
- Organic 3-month churn is estimated from the first three months of `finance_forecast.csv` and subtracted from the adjusted survey cancellation rate so the survey signal is on the same lift scale as the pilot and prior.
- The 3-month price-shock churn lift is treated as the full annual incremental churn rate. The assumption is that most price-shock churn occurs soon after the price change rather than compounding every quarter.
- New customers only assumes new subscribers average 6 paid months inside the 12-month decision window.
- Delay assumes 6 months of price exposure after the delay and a fixed research cost of $250,000.
- Monte Carlo uncertainty uses Normal draws for final posterior churn lift, contribution margin, CAC, and LTV months, with clipping to keep values economically valid.
- CRRA utility uses `gamma = 2` and a $500M contribution-profit wealth baseline.

## WTP data use

`wtp_segments.csv` is loaded and reviewed as a supplied input. The base recommendation does not add a fifth hybrid WTP option because the core rubric asks for the four defined options. The WTP file is best used as a follow-up segmentation input if Nimbus wants to test targeted pricing after the main rollout decision.
