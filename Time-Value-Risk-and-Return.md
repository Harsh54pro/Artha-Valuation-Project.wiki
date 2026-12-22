# Time value, risk and return

Two ideas hold up everything else in finance: money now is worth more than money later, and risk needs to be paid for.

## Time value of money

₹100 today can earn a return, so it is worth more than ₹100 next year. **Discounting** turns a future amount into today's value.

```
Future value  = amount × (1 + r)^n
Present value = amount ÷ (1 + r)^n
```

`r` is the yearly rate and `n` the number of years. The **discount factor** is 1 ÷ (1 + r)^n.

| ₹100 received in | Worth today at 6% | at 10% | at 15% |
|---|---|---|---|
| 1 year | 94.3 | 90.9 | 87.0 |
| 5 years | 74.7 | 62.1 | 49.7 |
| 10 years | 55.8 | 38.6 | 24.7 |
| 20 years | 31.2 | 14.9 | 6.1 |

Two lessons: distant money is worth little, and the rate matters more the longer you wait.

## Four shortcuts

| Pattern | Present value | Used for |
|---|---|---|
| Level amount for ever (perpetuity) | C ÷ r | Preference shares |
| Growing for ever (growing perpetuity) | C₁ ÷ (r − g) | Terminal value, dividend models |
| Level amount for n years (annuity) | C × [1 − (1 + r)^−n] ÷ r | Loans, leases |
| Uneven amounts | Discount each one and add | DCF |

C₁ is the *next* payment. The growing perpetuity works only when `g` is below `r`.

**Example.** ₹10 next year, growing 5% a year for ever, at a required return of 11%: 10 ÷ (0.11 − 0.05) = ₹167. At 10% it is ₹200. One point on the rate moved the value by 20%.

## Mid-year discounting

Cash arrives through the year, not on its last day. Counting it as arriving in the middle is closer to the truth, so year 1 is discounted by half a year. Artha's DCF does this.

## Nominal and real

- **Nominal** rates include inflation. **Real** rates do not.
- (1 + nominal) = (1 + real) × (1 + inflation)
- Match them. Nominal cash flows need a nominal rate, rupee cash flows need a rupee rate.

## Risk and return

Risk in finance means the result may differ from what you expected. **Volatility**, the standard deviation of returns, measures how widely.

| Kind of risk | Example | Can you spread it away? |
|---|---|---|
| Company risk (unsystematic) | A factory fire, a lost customer | Yes, by owning many shares |
| Market risk (systematic) | Recession, interest rates | No |

Because company risk can be spread away cheaply, the market is not expected to pay you for it. You are paid for market risk. **Beta** measures how much of it a share carries.

## The capital asset pricing model (CAPM)

```
Cost of equity = risk-free rate + beta × equity risk premium
```

- **Risk-free rate:** what you earn with no risk of default.
- **Equity risk premium:** the extra return investors require for holding shares.
- **Beta:** 1 moves with the market, 1.5 moves half as much again, 0.5 moves half as much.

CAPM is simple and widely used. It is also imperfect: studies find that size and price-to-book explain returns that beta does not. Use its answer as an estimate. See [References](https://github.com/Harsh54pro/Artha-Valuation-Project/wiki/References#risk-return-and-the-cost-of-capital).

**Next:** [Cost of capital](https://github.com/Harsh54pro/Artha-Valuation-Project/wiki/Cost-of-Capital)
