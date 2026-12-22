# Ratios

A number alone says little. Ratios make companies of different sizes comparable, and one company comparable with its own past.

## Growth

| Ratio | Formula | Tells you |
|---|---|---|
| Sales growth | this year ÷ last year − 1 | How fast the business is getting bigger |
| CAGR | (last ÷ first)^(1 ÷ years) − 1 | The steady yearly rate that gives the same result |
| EPS growth | on earnings per share | Growth for each share, after new shares are issued |

**Example.** ITC's sales rose from ₹53,155 crore in FY2021 to ₹89,913 crore in FY2026. That is five years of growth:

```
CAGR = (89,913 ÷ 53,155)^(1/5) − 1 = 11.1% a year
```

## Margins

| Ratio | Formula |
|---|---|
| Gross margin | (sales − cost of goods sold) ÷ sales |
| EBITDA margin | EBITDA ÷ sales |
| EBIT margin | EBIT ÷ sales |
| Net margin | net profit ÷ sales |

ITC's FY2026 EBIT margin: 25,607 ÷ 89,913 = 28.5%.

## Returns

| Ratio | Formula | Compare with |
|---|---|---|
| Return on equity (ROE) | profit for owners ÷ equity | [Cost of equity](https://github.com/Harsh54pro/Artha-Valuation-Project/wiki/Cost-of-Capital) |
| Return on capital employed (ROCE) | EBIT ÷ (equity + borrowings) | Cost of capital before tax |
| Return on invested capital (ROIC) | EBIT after tax ÷ capital invested in the business | [Cost of capital (WACC)](https://github.com/Harsh54pro/Artha-Valuation-Project/wiki/Cost-of-Capital) |
| Return on assets (ROA) | net profit ÷ total assets | Similar companies. Most used for banks |

**ROIC against the cost of capital is the most important comparison in finance.** Growth adds value only when the return is above the cost. [See why](https://github.com/Harsh54pro/Artha-Valuation-Project/wiki/Corporate-Finance#when-growth-creates-value).

### DuPont: what drives ROE

```
ROE = net margin × asset turnover × leverage
    = (profit ÷ sales) × (sales ÷ assets) × (assets ÷ equity)
```

Two companies can both earn 20% on equity. One does it with good margins, the other with a lot of debt. The second is riskier.

## Working capital

| Ratio | Formula | Good sign |
|---|---|---|
| Days to collect (DSO) | receivables ÷ sales × 365 | Lower |
| Days of stock (DIO) | inventories ÷ cost of goods sold × 365 | Lower |
| Days to pay (DPO) | payables ÷ cost of goods sold × 365 | Higher, if suppliers agree to it |
| Cash conversion cycle | DSO + DIO − DPO | Lower. Below zero means suppliers fund the business |
| Current ratio | current assets ÷ current liabilities | Above 1 |

Artha measures all three on sales, because the NSE form has no single line for cost of goods. Do not compare its days with a site that uses cost.

## Debt

| Ratio | Formula | Tells you |
|---|---|---|
| Debt to equity | borrowings ÷ equity | How much is funded by lenders |
| Net debt ÷ EBITDA | (borrowings − cash) ÷ EBITDA | Roughly how many years of profit would repay the debt |
| Interest cover | EBIT ÷ finance costs | How easily it pays its interest |

## Quality of profit

| Ratio | Formula | Good sign |
|---|---|---|
| Cash conversion | operating cash flow ÷ net profit | Near or above 100% over several years |
| Free cash flow | operating cash flow − capital spending | Positive, unless it is investing heavily |
| Payout ratio | dividends ÷ net profit | Depends on whether it has better uses for the money |

Profit that never turns into cash deserves a closer look.

## Market multiples

P/E, P/B, EV/EBITDA and EV/sales compare a price with a company's figures. They have [their own page](https://github.com/Harsh54pro/Artha-Valuation-Project/wiki/Comparable-Companies).

## Traps

- **Opening, closing or average?** ROE can use equity at the start, the end or the average of the year. Artha's Excel ratios use year-end equity. Its residual income model uses opening equity. Compare like with like.
- **High ROE can be a warning.** Large buybacks, losses or debt shrink equity and push ROE up.
- **Compare within an industry.** A 5% margin is weak for software and fine for a trader.
- **One year is not a trend.** Look at five.

**Next:** [Time value, risk and return](https://github.com/Harsh54pro/Artha-Valuation-Project/wiki/Time-Value-Risk-and-Return)
