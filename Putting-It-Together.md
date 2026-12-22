# Putting it together

Four methods give four answers. This page covers how to combine them, and how far to believe the result.

## Pick methods that suit the company

| Company | Good first choice | Avoid |
|---|---|---|
| Steady, with a long record | DCF, then comparables as a check | |
| Bank, finance company, insurer | Residual income, P/B, dividend discount | FCFF DCF, EV/EBITDA |
| Group with several businesses | Sum of the parts | One multiple for the whole group |
| Young and loss-making | EV/sales, DCF with scenarios | P/E |
| Cyclical, such as steel | DCF on average-year margins | P/E at the top of the cycle, when it looks cheapest |
| Holding company | Value of what it owns, less a discount | P/E |

**Judge the fit before looking at the price.** Otherwise it is easy to keep the methods that agree with you.

## How Artha combines them

Each method gets a weight: 1 if it suits the company, ½ if it is usable, 0 if it is weak. For ITC:

| Method | Value, ₹ | Fit | Weight | Reason |
|---|---|---|---|---|
| Sum of the parts | 381 | Good | 1 | Five separate businesses |
| DCF | 304 | Usable | ½ | It sold a business recently, and analysts expect a weaker year |
| Comparables | 725 | Weak | 0 | Most peers are in another industry |
| Residual income | 130 | Set aside | 0 | Counts only for lenders |

```
(381 × 1 + 304 × ½) ÷ 1.5 = ₹356
```

The weights are judgements, not measurements. You can change them on the Summary tab.

## Read the answer

- **Against the price:** 356 ÷ 301.90 − 1 = 17.8% above.
- **Margin of safety:** the gap you want before relying on a value, because the value may be wrong. The less certain it is, the larger the gap should be.
- **Do the methods agree?** Methods that agree are not proof, since they share some inputs. Methods that disagree tell you what to look at.

If your value and the price are far apart, ask first what the market may know that you do not.

## Scenarios

One forecast hides uncertainty. Write three: better, expected and worse. Say what would have to happen in each. If you give each a chance, multiply and add:

**Example.** ₹450 × 25% + ₹350 × 50% + ₹200 × 25% = ₹337.50.

## How far to trust it: we tested

Artha's DCF was run on 79 large Indian companies, as of June 2023, 2024 and 2025, using only what was known at each date.

- **It did not reliably pick shares that went on to do better.**
- It did no better than a plain low P/E.
- Its typical value was about a third of the share price, on all three dates.
- Its margin forecasts were good, within 2 to 3 points. Its growth forecasts were not, typically out by 6 to 8 points a year.

The test could not include analyst forecasts, which the live version uses, and it covered only the DCF. [Full method and results](https://github.com/Harsh54pro/Artha-Valuation-Project/blob/main/docs/06_PAST_TEST.md).

**So use valuation to understand what a price assumes.** Do not treat it as a list of shares to buy.

## A checklist before you believe a valuation

- [ ] Are the accounts consolidated, and free of one-offs?
- [ ] Do the currency and inflation of the cash flows match the rate?
- [ ] Is long-run growth at or below the risk-free rate?
- [ ] Does growth come with the investment needed to produce it?
- [ ] How much of the value comes after the forecast years?
- [ ] Are all debts taken off, including leases and outside shareholders?
- [ ] Is every new share counted, including options?
- [ ] Would you accept the assumptions if you did not know the share price?

## Biases to watch in yourself

| Bias | What it looks like |
|---|---|
| Anchoring | Your value ends up suspiciously close to the price |
| Confirmation | You read only what supports your view |
| Overconfidence | Your range is too narrow |
| Story over numbers | A great product is taken to mean a great investment |

**Next:** [Corporate finance](https://github.com/Harsh54pro/Artha-Valuation-Project/wiki/Corporate-Finance)
