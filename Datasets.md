# Datasets

Where the numbers come from, what each is good for, and where it can mislead. The first part covers what Artha uses. The second lists sources worth knowing for your own research.

> **Free to read is not free to republish.** Each source has its own terms. NSE and Yahoo limit how their data may be shared. Check before you publish or sell anything built on them.

## What each valuation needs

| Input | DCF | Residual income | Comparables | Sum of the parts | Source |
|---|---|---|---|---|---|
| Income statement | ● | ● | ● | ● | NSE filings, Yahoo |
| Balance sheet | ● | ● | ● | ● | NSE filings, Yahoo |
| Cash flow statement | ● | dividends only | | | NSE filings |
| Segment results | | | | ● | NSE filings |
| Share price and count | ● | ● | ● | ● | Yahoo, NSE filings |
| Analyst forecasts | ● | ● | ● | | Yahoo |
| Bond yield and risk premium | ● | ● | | | RBI, Damodaran |
| Index history, for beta | ● | ● | | | NSE |
| Industry averages | for beta | ● | | ● | Damodaran |

# Used by Artha

## NSE filings

The main source for company accounts. They are the companies' own filings in **XBRL**, a format computers can read.

| | |
|---|---|
| Find it | [Integrated filings](https://www.nseindia.com/companies-listing/corporate-integrated-filing), [older results](https://www.nseindia.com/companies-listing/corporate-filings-financial-results), [annual reports](https://www.nseindia.com/companies-listing/corporate-filings-annual-reports) |
| Contains | Income statement, balance sheet, cash flow, segments, shareholding, announcements, annual report PDFs |
| History | Income from about FY2019, cash flow from FY2021, full balance sheets from FY2023 |
| Updated | Every quarter. Balance sheet and cash flow every half year |
| Watch out | Companies make tagging mistakes. Older figures are as first filed, not restated. Artha does not read the bank, finance company and insurer forms yet |

Artha checks that each filing adds up, and leaves out any that fail.

## NSE index history

Daily levels of the Nifty 50 and Nifty 500, used to measure [beta](https://github.com/Harsh54pro/Artha-Valuation-Project/wiki/Cost-of-Capital#step-3-beta). Browse at [NSE](https://www.nseindia.com/) or [Nifty Indices](https://www.niftyindices.com/). These price indices leave out dividends. The versions that include them are called **total return indices (TRI)**, and are the fair ones for judging a fund.

## Yahoo Finance

Read through the free [yfinance](https://github.com/ranaroussi/yfinance) package, which is unofficial.

| | |
|---|---|
| Contains | Daily prices, dividends, splits, company profiles, standardised statements, analyst averages |
| History | Prices often go back decades. Statements usually 4 to 5 years |
| Watch out | Its betas for Indian shares were close to zero when we checked. Some companies are shown in US dollars. Its ready-made EV/EBITDA can divide rupees by dollars. Its definitions differ from the filings |

Artha calculates its own betas and multiples for these reasons.

## Reserve Bank of India

The [RBI home page](https://www.rbi.org.in/) gives the government bond yield nearest ten years, used for the risk-free rate, and the rupee-dollar rate. For long histories use its database, [DBIE](https://data.rbi.org.in/).

## Damodaran: industry averages and country risk

Professor Aswath Damodaran of NYU Stern publishes free tables covering tens of thousands of companies. [Current data page](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datacurrent.html).

| Table | Used for |
|---|---|
| Betas by industry | Industry beta |
| Country risk premiums | India's equity premium and default spread |
| Ratings and spreads | Cost of debt from interest cover |
| EV/EBIT, EV/sales and P/B by industry | Sum of the parts |
| Returns, margins, growth, capital spending, working capital | Comparing a company with its industry |

**Updated** each January, with country risk also mid-year. **Watch out:** an average can rest on very few Indian companies, so look at the count. His cost of capital tables are in US dollars unless they say otherwise.

## Annual reports

Artha reads the notes to the accounts from the newest annual report: fixed assets, borrowings, receivables by age, tax, leases, contingent liabilities and more. **The notes are often where the real story is.** Always check a figure against the page it came from, because tables copied from PDFs can shift columns.

## News

Headlines and links come from the public feeds of Economic Times, Business Standard, Mint, BusinessLine and CNBC TV18. Company announcements come from NSE. News never feeds into a valuation.

## Files in this project

| File | Contents |
|---|---|
| [demo/ITC.json](https://github.com/Harsh54pro/Artha-Valuation-Project/blob/main/demo/ITC.json) | A small dated copy of ITC, used by the live demo |
| [demo/made_up.py](https://github.com/Harsh54pro/Artha-Valuation-Project/blob/main/demo/made_up.py) | Four invented companies, safe to use anywhere |
| [data/](https://github.com/Harsh54pro/Artha-Valuation-Project/tree/main/data) | Figures typed in from published reports of Persistent Systems and Coforge |
| [Data dictionary](https://github.com/Harsh54pro/Artha-Valuation-Project/blob/main/docs/DATA_DICTIONARY.md) | What every figure means, and every rule applied to it |

# Other useful sources

Artha does not use these. They are good for learning and for your own projects.

## Companies and markets

| Source | Good for |
|---|---|
| [BSE](https://www.bseindia.com/) | Filings and announcements. A second check on NSE |
| [Screener.in](https://www.screener.in/) | Ten-year summaries of Indian companies |
| [SEBI](https://www.sebi.gov.in/) | Rules, IPO documents, takeover offers |
| [AMFI](https://www.amfiindia.com/) | Mutual fund values, and the official large, mid and small company lists |
| Company investor pages | Presentations, call transcripts, annual reports |

## Economy

| Source | Good for |
|---|---|
| [MoSPI](https://www.mospi.gov.in/) | GDP, consumer inflation, industrial output |
| [Office of the Economic Adviser](https://eaindustry.nic.in/) | Wholesale inflation |
| [India Budget](https://www.indiabudget.gov.in/) | Government spending, Economic Survey |
| [World Bank](https://data.worldbank.org/country/india) | Long histories, comparing countries |
| [IMF Data](https://data.imf.org/) | Forecasts and world figures |
| [FRED](https://fred.stlouisfed.org/) | Interest rates and world series, easy to download |

## Before you use any dataset

1. Who publishes it, and when was it updated?
2. What are the units: rupees, lakh, crore or dollars?
3. Consolidated or standalone? Restated or as first reported?
4. Does it include companies that later failed? Leaving them out makes past results look too good. This is **survivorship bias**.
5. In a test on past dates, was the figure already public on that date? Using later figures is **look-ahead bias**.
6. Are you allowed to share it?
