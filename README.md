# Customer Lifetime Value with BG/NBD (CDNOW)

Mini-project estimating customer purchase behaviour with the BG/NBD model in R, using the CDNOW dataset (2,357 customers, 6,696 transactions, 1997–1998).

## Key findings
- 60% of customers never made a repeat purchase, yet the average is 2 purchases per customer – the "average customer" doesn't exist.
- The top 10% of customers made 58% of all repeat purchases.
- While active, a customer buys ~2.9 times per year; after each purchase there is a ~25% chance they leave for good.
- Estimated parameters (r = 0.242, α = 4.402, a = 0.803, b = 2.462) closely replicate Fader, Hardie & Lee (2005).
- Holdout validation (39 weeks): the model predicted 1,639 repeat transactions vs. 1,877 actual (−12.7%). Christmas explains only about 16% of the gap. The model underpredicts across most of the holdout period, and the reason is not yet clear.
- Adding the Gamma-Gamma spend model, the predicted 39-week customer value was $59,404 vs. $70,792 actual (−16.1%). Most of the gap comes from underpredicted purchase counts, not spend per purchase.
- K-means on recency, frequency and monetary value (k = 3) split customers into loyal (27%), one-time high spenders (31%) and one-time low spenders (42%). Loyal customers generated about 73% of holdout revenue.
- The model underpredicted one-time high spenders by about 41% ($9.7 vs. $16.5 per customer). Gamma-Gamma ignores the first purchase, so every one-time buyer gets the same expected spend per purchase ($35.2).

## Tools
R, CLVTools, tidyverse, Quarto, Positron