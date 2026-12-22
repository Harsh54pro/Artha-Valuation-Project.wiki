# Financial statements

Every valuation starts from three reports. They describe the same year from three sides.

| Statement | Question | Covers |
|---|---|---|
| Income statement (profit and loss) | Did it make a profit? | A period, such as a year |
| Balance sheet | What does it own and owe? | One day |
| Cash flow statement | Where did the cash come from and go? | A period |

## Income statement

Read it from the top down. Each line takes something off.

| Line | What it means | ITC FY2026, ₹ crore |
|---|---|---|
| Revenue from operations | Sales of goods and services | 89,913 |
| − Operating costs | Materials, staff, power, marketing | |
| **= EBITDA** | Profit before interest, tax, depreciation and amortisation | 27,318 |
| − Depreciation and amortisation | The year's share of what long-lived assets cost | 1,711 |
| **= EBIT, or operating profit** | What the business earns before lenders, tax and owners | 25,607 |
| + Other income | Mostly interest and dividends on spare cash | 2,426 |
| − Finance costs | Interest on borrowings and leases | 85 |
| **= Profit before exceptional items and tax** | | 27,948 |
| ± Exceptional items | Large one-offs, such as a sale or a penalty | −292 |
| − Tax | | |
| **= Net profit (PAT)** | What is left for owners | 20,689 for ITC's own shareholders |

Indian companies report *profit before exceptional items and tax*, not EBIT. So EBIT is worked back:

```
EBIT = profit before exceptional items and tax + finance costs − other income
     = 27,948 + 85 − 2,426 = 25,607
```

**Why leave out other income?** It comes from cash and investments, not from the business. A DCF values the business first and adds the cash and investments afterwards. Counting both would count them twice.

## Balance sheet

```
Assets = Equity + Liabilities
```

- **Assets:** factories, brands, stock, money owed by customers, investments, cash.
- **Liabilities:** borrowings, lease debt, money owed to suppliers, tax due.
- **Equity, or book value:** what is left for owners.

Two groups matter most for valuation:

- **Operating items** run the business: receivables, inventories, payables, fixed assets.
- **Financing items** pay for it, or sit beside it: borrowings, leases, cash, investments.

## Cash flow statement

| Section | Contains |
|---|---|
| Operating | Cash from customers, less cash paid to run the business and tax |
| Investing | Buying and selling assets, companies and investments |
| Financing | Borrowing, repaying, share issues, dividends |

**Profit is not cash.** A sale on credit is profit today and cash later. Buying a machine takes cash today and reduces profit slowly, as depreciation.

## How the three connect

1. Net profit, less dividends, adds to equity on the balance sheet.
2. Net profit is the starting point of operating cash flow.
3. The final line of the cash flow statement is the change in cash on the balance sheet.

## Things to know about Indian accounts

- **Consolidated or standalone.** Consolidated includes subsidiaries. Use it for valuation where it exists. Standalone is the parent company alone.
- **The year ends on 31 March** for most companies.
- **How often.** Results come every quarter. The balance sheet and cash flow come only every half year.
- **Ind AS** is the accounting rulebook for listed companies. It is close to international standards (IFRS). Useful ones: 116 leases, 108 segments, 115 revenue, 33 earnings per share, 36 impairment, 110 consolidation.
- **Banks, finance companies and insurers** report in different formats. EBITDA and free cash flow do not mean much for them.

## Traps

| Trap | What to do |
|---|---|
| One-off gains or losses in profit | Look for exceptional items and discontinued operations |
| A business was sold or split off | Past sales are not comparable. ITC separated its hotels in 2025 |
| A big acquisition | Growth may be bought, not earned |
| Restated figures | Last year's number in this year's report may differ from the original |
| Leases | Check whether lease debt is included in borrowings |
| Data sites | Definitions differ. Yahoo shows ITC's FY2026 revenue as 78,213 crore, against 89,913 as filed |

**Next:** [Ratios](https://github.com/Harsh54pro/Artha-Valuation-Project/wiki/Ratios)
