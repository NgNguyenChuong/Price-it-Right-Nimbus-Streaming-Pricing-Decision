# Decision Memo: Standard Tier Pricing

**To:** CFO, Nimbus Streaming  
**From:** Strategy / Decision Science  
**Date:** June 26, 2026  
**Re:** Recommendation on the proposed $12.99 to $14.99 Standard tier price change

## Recommendation

Proceed with **Full rollout**. Expected 12-month incremental contribution profit is **$17.8M**, with a simulated 90% interval of **$4.4M to $30.9M**. Full rollout is the highest-profit option in **98.6%** of Monte Carlo scenarios and is also favored by expected value, CRRA certainty equivalent, and minimax regret.

## What's behind the number

The raw pilot comparison overstated price-driven churn because pilot subscribers were more urban and higher income than the control group. The naive 3-month churn lift was **4.86 percentage points**; after inverse propensity weighting on urban, income bracket, tenure, engagement, and plan type, the estimate fell to **3.70 percentage points** with a bootstrap SE of **0.30 percentage points**.

I then combined three signals in a Normal-Normal Bayesian update. Comparable industry price increases between 10% and 20% produced a prior mean churn lift of **3.26 percentage points**. Updating with the IPW pilot produced Posterior 1 at **3.66 percentage points**. A survey likelihood, deflating stated cancellation intent by a 0.50 stated-to-revealed ratio and subtracting organic 3-month churn, produced the final posterior mean of **3.77 percentage points** with posterior SD of **0.25 percentage points**.

The cost-benefit model compares the $2 monthly price increase against lost lifetime value and replacement CAC from incremental churn. At the posterior mean, Full rollout generates about **$17.8M** in central-case incremental contribution, versus **$8.6M** for Delay, **$2.4M** for New customers only, and **$0** for Hold.

## What could change the answer

The break-even 3-month churn lift for Full rollout is **5.38 percentage points**, above the posterior mean of **3.77 percentage points**. Under the final posterior, the probability that realized lift exceeds break-even is **less than 0.01%**. The recommendation would flip only if churn response or lost subscriber value is materially worse than the evidence currently supports.

| Driver flexed | Low profit | High profit | Profit swing |
|---|---:|---:|---:|
| LTV months (24 to 36) | $10.5M | $25.1M | $14.6M |
| Churn lift (+/- 1 posterior SD) | $15.0M | $20.5M | $5.5M |
| CAC ($25 to $45) | $16.3M | $19.3M | $3.0M |
| Contribution margin (58% to 66%) | $16.3M | $19.3M | $3.0M |

The main condition that could change the call is evidence that incremental churners have much longer remaining tenure than the finance forecast assumes, or that observed churn after launch approaches the **5.38 percentage point** break-even threshold.

## Recommended next steps

1. Launch Full rollout with weekly churn monitoring for the first 12 weeks, segmented by tenure, income bracket, and engagement score.
2. Set a tripwire: pause or roll back if cumulative incremental 3-month churn is projected to exceed **5.0 percentage points** by week 8, or if high-tenure subscribers show churn more than **1.5x** the pilot-adjusted expectation.
3. Keep the NewOnly and Delay economics as contingency plans, but use them only if early monitoring indicates the posterior churn lift is materially too optimistic.

See `starter/nimbus_decision_starter.ipynb` for the full methodology, data lineage, and uncertainty quantification.
