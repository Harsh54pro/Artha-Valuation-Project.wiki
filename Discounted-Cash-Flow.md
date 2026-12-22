# Discounted cash flow (DCF)

A business is worth the cash it will produce for the people who fund it, in today's money. A DCF forecasts that cash, discounts it, and adds it up.

## The steps

1. Forecast free cash flow for some years.
2. Estimate a terminal value for all the years after that.
3. Discount both at the [cost of capital](https://github.com/Harsh54pro/Artha-Valuation-Project/wiki/Cost-of-Capital). The total is **enterprise value**.
4. Add cash and investments, subtract debt and outside owners. That is **equity value**.
5. Divide by the number of shares.

## Free cash flow to the firm (FCFF)

```
  EBIT × (1 − tax)              operating profit after tax (NOPAT)
+ depreciation                  a cost that takes no cash this year
− capital spending              new factories, machines, software
− lease payments                stand in for newly leased assets
− increase in working capital   cash tied up in stock and unpaid bills
= free cash flow
```

**ITC in FY2026, ₹ crore:** 19,162 + 1,711 − 2,132 − 68 − 2,586 = about **16,086**.

**A quick check:** cash from operations less capital spending and leases is 18,464 − 2,132 − 68 = 16,264. The two are close, so the forecast starts from a sound base.

## Forecasting

| Input | How Artha starts | ITC |
|---|---|---|
| Sales growth, years 1 and 2 | Analysts' average, where there is one | −0.4%, 9.4% |
| Year 3 | Midway between year 2 and past growth | 10.2% |
| Later years | Slows evenly to long-run growth | down to 5% |
| Operating margin | Moves to its five-year average by year 5 | 30.1% |
| Capital spending | Three-year average, then what growth needs | 3.2% of sales |
| Working capital | Share of each extra rupee of sales | 13.3% |
| Long-run growth | 5%, or the risk-free rate if lower | 5% |

Every one of these can be changed on the page. They are starting points, not predictions.

**Without analyst forecasts,** growth starts at the average of the company's own past growth and 10%, about how fast India's economy has grown with inflation included. In tests, past growth alone was a poor guide to future growth.

## Terminal value

You cannot forecast for ever, so after year 10 the business is assumed to grow at one steady rate.

```
Terminal value = profit after tax in year 11 × (1 − g ÷ ROIC) ÷ (WACC − g)
```

The part `g ÷ ROIC` is the share of profit that must be reinvested to grow. **Growth is not free.** A company growing at 5% with a 15.6% return must put back 32% of its profit.

Three checks:

- **Growth** should not pass the risk-free rate. Nothing outgrows the economy for ever.
- **Share of value.** For ITC, 60% comes from after year 10. Above 80%, you are mostly valuing a guess.
- **Implied multiple.** ITC's terminal value is 9.4 times EBITDA in year 10. Ask whether someone would pay that.

## From enterprise to equity value

ITC, ₹ crore, balance sheet of 30 September 2026:

| | |
|---|---|
| Cash flows, years 1 to 10, in today's money | 136,801 |
| Terminal value, in today's money | 203,118 |
| **Enterprise value** | **339,919** |
| + Cash, bank balances, investments and associates | 34,148 |
| − Borrowings and lease debt | 491 |
| − Minority interest | 538 |
| **Equity value** | **373,037** |
| ÷ Shares, crore | 1,253.8 |
| Value per share at 30 September | 297.5 |
| **Moved forward 83 days to the price date** | **304** |

Year 1 counts only the half after the newest balance sheet, because the cash from the first half is already in it.

## Test it

The **sensitivity table** shows the value for different growth and discount rates. ITC's middle range is ₹256 to ₹381. If a small change turns "cheap" into "expensive", you do not know which it is.

A **reverse DCF** asks the opposite question: what growth does today's price need? It is often the most useful output, because you only have to judge whether that growth is believable.

## FCFF or FCFE

| | Free cash flow to the firm | Free cash flow to equity |
|---|---|---|
| Belongs to | Lenders and owners | Owners only |
| Interest and borrowing | Not included | Interest paid out, new borrowing added |
| Discount at | WACC | Cost of equity |
| Gives | Enterprise value | Equity value |

Never mix the two rows. Discounting FCFF at the cost of equity is a common mistake.

## When not to use it

- **Banks, finance companies and insurers.** Use [residual income](https://github.com/Harsh54pro/Artha-Valuation-Project/wiki/Residual-Income) or a dividend model.
- **Companies making losses,** unless you have a believable path to profit.
- **Groups with a large lending business.** Value the parts separately.

**Next:** [Residual income](https://github.com/Harsh54pro/Artha-Valuation-Project/wiki/Residual-Income)
