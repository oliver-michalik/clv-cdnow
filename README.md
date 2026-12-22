# Customer Lifetime Value with BG/NBD (CDNOW)

Mini-project estimating customer purchase behaviour with the BG/NBD model in R, using the CDNOW dataset (2,357 customers, 6,696 transactions, 1997–1998).

## Key findings
- 60% of customers never made a repeat purchase, yet the average is 2 purchases per customer – the "average customer" doesn't exist.
- The top 10% of customers made 58% of all repeat purchases.
- While active, a customer buys ~2.9 times per year; after each purchase there is a ~25% chance they leave for good.
- Estimated parameters (r = 0.242, α = 4.402, a = 0.803, b = 2.462) closely replicate Fader, Hardie & Lee (2005).
- Holdout validation (39 weeks): the model predicted 1,639 repeat transactions vs. 1,877 actual (−12.7%). Christmas explains only about 16% of the gap. The model underpredicts across most of the holdout period, and the reason is not yet clear.

## Tools
R, CLVTools, tidyverse, Quarto, Positron