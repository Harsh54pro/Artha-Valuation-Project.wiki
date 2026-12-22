# Corporate finance

Valuation asks what a company is worth. Corporate finance asks what its managers should do to make it worth more. There are three decisions:

1. **Invest:** which projects?
2. **Finance:** debt or equity?
3. **Pay out:** how much goes back to owners?

## Choosing projects

| Tool | Rule | Weakness |
|---|---|---|
| **Net present value (NPV)** | Accept if above zero | Needs a good discount rate |
| Internal rate of return (IRR) | Accept if above the cost of capital | Can mislead on projects of different size, or with cash going out twice |
| Payback period | Shorter is better | Ignores everything after payback, and the time value of money |
| Profitability index | Accept if above 1 | Can rank projects wrongly |

**Example.** Spend ₹100 now, receive ₹60 in one year and ₹60 in two, at a 10% cost of capital:

```
NPV = −100 + 60 ÷ 1.10 + 60 ÷ 1.10² = +4.1
IRR = 13.1%, the rate that makes NPV zero
```

Both say accept. **When NPV and IRR disagree, trust NPV,** because it measures rupees of value added.

Count only what changes because of the project. Ignore **sunk costs**, which are already spent. Include **opportunity costs**, such as the rent a building could have earned.

## When growth creates value

Growth needs investment. It adds value only if that investment earns more than the cost of capital. Take a company with a profit after tax of ₹100 next year and a cost of capital of 10%:

```
Value = 100 × (1 − g ÷ ROIC) ÷ (10% − g)
```

| Return on new investment (ROIC) | No growth | 3% growth | 5% growth |
|---|---|---|---|
| 8% | 1,000 | 893 | 750 |
| 10% | 1,000 | 1,000 | 1,000 |
| 15% | 1,000 | 1,143 | 1,333 |
| 20% | 1,000 | 1,214 | 1,500 |

Read across the first row: **growing at a poor return destroys value.** Along the second, growth adds nothing.

## Debt or equity

| | Debt | Equity |
|---|---|---|
| Must be paid | Yes | No |
| Cost | Lower | Higher |
| Interest reduces tax | Yes | No |
| Risk to the company | Failure if it cannot pay | None, but owners are diluted |

What theory says:

- **Modigliani and Miller (1958):** in a perfect market with no taxes, the mix does not change what a company is worth. Real-world effects come from what that leaves out.
- **Trade-off theory:** debt saves tax, but too much raises the cost of financial distress. The best level lies between.
- **Pecking order theory:** managers prefer their own cash first, then debt, then new shares.

A little debt can lower WACC. A lot raises it, because both lenders and owners ask for more.

**Operating leverage** comes from fixed costs, **financial leverage** from fixed interest. A company with high amounts of both can swing from large profits to large losses.

## Paying owners

- **Dividends** are cash paid for each share.
- **Buybacks** reduce the number of shares. They help the remaining owners only when shares are bought below what they are worth.
- **Bonus issues and splits** create more shares and no value. The pie is cut into more slices.

A company should pay out cash it cannot invest above its cost of capital.

**Dividend discount model:** for a steady payer, value = next year's dividend ÷ (cost of equity − growth). Artha does not use this as a separate method.

## Working capital

The **cash conversion cycle** is the time between paying suppliers and being paid by customers. Shortening it frees cash without borrowing. A profitable company can still fail if it runs out of cash.

## Bonds and interest rates

A bond pays interest and returns its face value at the end. When market rates rise, existing bonds fall in price, since new ones pay more.

- **Yield to maturity** is the yearly return if you hold the bond to the end and every payment is made.
- **Credit spread** is the extra yield over a government bond, for the risk of not being paid.
- **Duration** measures how strongly the price reacts to rates.

**Example.** A 3-year bond with a ₹100 face value and an 8% yearly coupon is worth ₹100 at an 8% market rate, and ₹97.5 at 9%.

## Mergers and takeovers

A takeover creates value only if:

```
Synergies > premium paid + cost of doing the deal
```

- **Control premium:** what a buyer pays above the market price to control the company.
- **Synergies:** cost savings or extra sales that need the merger to happen.
- **Accretive or dilutive:** whether earnings per share rise or fall. A deal can raise EPS and still destroy value.
- **Leveraged buyout (LBO):** a purchase funded mostly by debt, repaid from the company's own cash flow.
- **Demerger:** a business is separated and given to the owners as new shares.

## Who decides

Managers run the company, but owners bear the results. When their interests differ, that is an **agency problem**. In India, control often sits with a **promoter**, so also look at related-party transactions, pledged shares and how smaller owners are treated.

**Look up any term:** [Glossary](https://github.com/Harsh54pro/Artha-Valuation-Project/wiki/Glossary)
