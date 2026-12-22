# Cost of capital

The cost of capital is the return that the people funding a company require. It is the rate used to discount its cash flows, and the hurdle its investments must clear.

```
WACC = E/(D+E) × cost of equity  +  D/(D+E) × cost of debt × (1 − tax)
```

`E` is the market value of the shares and `D` the debt. WACC stands for weighted average cost of capital.

## Step 1: risk-free rate

Start from the yield on a 10-year government bond in the same currency as the cash flows. India's government could in theory fail to pay, so its yield includes a little default risk. Take that out:

```
Risk-free rate = 10-year bond yield − India's default spread
               = 7.26% − 1.75% = 5.51%
```

## Step 2: equity risk premium

Artha uses Professor Damodaran's estimate for India, dated July 2026:

```
India's premium = mature market premium + country risk premium
                = 4.20% + 2.72% = 6.92%
```

> **Do not count country risk twice.** His India premium already includes it. That is why the default spread is taken out of the bond yield in step 1.

## Step 3: beta

Beta is the slope of a share's returns against the market's. Artha uses five years of monthly returns against the Nifty 50.

One company's beta is a rough measurement. ITC's is 0.92, but its likely range is about 0.59 to 1.25. So three readings are averaged:

| Reading | ITC |
|---|---|
| Its own beta | 0.92 |
| The middle of six peers | 0.95 |
| Its industry, worldwide | 0.36 |
| **Average used** | **0.74** |

The three do not agree well here, which is a good reason to test other values.

### Taking debt out of beta, and putting it back

Debt makes shares riskier. To compare companies, remove the effect of each one's debt, then add back the effect of yours.

```
Unlevered beta = beta ÷ [1 + (1 − tax) × D/E]
Relevered beta = unlevered beta × [1 + (1 − tax) × D/E]
```

This is often called the Hamada equation. It assumes that debt itself carries no market risk, so it is less reliable for companies with a lot of debt.

### Blume adjustment

Betas tend to drift towards 1 over time. A common correction is ⅔ × beta + ⅓. For ITC it gives 0.94. Artha shows it as a choice.

## Step 4: cost of equity

```
5.51% + 0.742 × 6.92% = 10.64%
```

## Step 5: cost of debt

What would the company pay to borrow today? Artha estimates a credit rating from interest cover, then adds that rating's spread to the government bond yield.

- ITC's EBIT covers its interest about 300 times, which points to AAA and a spread of 0.40%.
- Before tax: 7.26% + 0.40% = 7.66%.
- Interest reduces tax, so after tax: 7.66% × (1 − 25.17%) = 5.73%.

**Why not interest paid ÷ debt?** Finance costs often include bank fees and charges on supplier credit. In our checks it gave 41% for one company with little debt.

**The tax rate.** Most Indian companies can choose a base rate of 22%. With a 10% surcharge and 4% cess it becomes 22% × 1.10 × 1.04 = 25.17%.

## Step 6: weights

Use **market** value for equity, not book value. Debt is usually close to its book value. ITC's debt, with leases, is only 0.6% of the total.

```
WACC = 99.4% × 10.64% + 0.6% × 5.73% = 10.61%
```

## How much it matters

ITC's DCF gives ₹304 at 10.61%. In the demo, change the beta to its own 0.92 and watch every value fall.

## Traps

| Trap | Why it is wrong |
|---|---|
| A dollar rate on rupee cash flows | Rupee inflation is higher, so the rate must be too |
| The repo rate as the risk-free rate | It is an overnight policy rate. A business needs a long-term one |
| Beta from a data site | Check the index. Yahoo's betas for Indian shares were close to zero when we looked, as if measured against a foreign index |
| Book value weights | Investors require a return on what their shares are worth now |
| WACC for a bank | Debt is a bank's raw material. Use the cost of equity only |
| One WACC for every project | A risky project needs a higher rate than a safe one in the same company |

**Next:** [Discounted cash flow](https://github.com/Harsh54pro/Artha-Valuation-Project/wiki/Discounted-Cash-Flow)
