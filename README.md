# Nifty 50 Value at Risk (VaR) Analysis

**Question:** How well do historical and parametric (normal) VaR estimate Nifty 50 daily losses?

**Method:** About 5 years of daily Yahoo Finance data to December 2026. Estimated 95% and 99% VaR two ways, then counted how often actual losses were worse than VaR.

| | 95% | 99% |
|---|---|---|
| Historical VaR | -1.37% | -2.19% |
| Parametric VaR | -1.39% | -1.99% |
| Days worse than parametric VaR | 4.78% (expected 5%) | 1.62% (expected 1%) |

![Return distribution](chart.png1)

**Findings:**
- At 95%, the normal model matched reality closely.
- At 99%, losses beyond VaR happened more often than expected.
- The worst day (4 Jun 2024) was 6.9 standard deviations below average, which a normal distribution treats as practically impossible. Real returns have fatter tails.

**Limitations:** One index and one period. The historical VaR check is in-sample, so it matches by design. Assumes 252 trading days and ignores volatility clustering.
