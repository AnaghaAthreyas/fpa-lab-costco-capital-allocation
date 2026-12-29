# FP&A Lab: Costco Capital Allocation and New Warehouse Economics

What does a new Costco warehouse have to earn to justify the capital behind it, and which levers move that return most?

This is an outside-in model built from Costco's public filings. Costco does not report margin or capital spending by warehouse, so the model uses three assumptions that I label and test.

Dashboard: [PASTE YOUR TABLEAU LINK]

## What I found

- A new warehouse opens at about 65% of the company's average sales per warehouse and reaches about 88% by year 9.
- On a base case of $128.7M of capex per net new warehouse, cash flow payback is about 11.4 years, and the after-tax return on capital reaches 10% in year 13.
- A mature warehouse needs about $435M in sales for a 10% after-tax return, against a company average of $292M.
- The assumption that matters most is the share of capex that goes to new warehouses. Moving it from 35% to 65% moves payback from 8.9 to 13.7 years.
- Operating income per warehouse rose from $10.6M to $12.6M in two years. The reported SG&A improvement in FY2026 disappears when gasoline price inflation is removed from sales.

## How it was built

1. Inputs from the filings, with tie-out checks to reported totals
2. Ramp of sales by year opened, chained across classes
3. Return model for one new warehouse: payback on cash flow and return on capital
4. Unit costs per warehouse and a bridge of operating income per warehouse
5. Sensitivity of payback and return to each lever
6. Check of every input against the filings
7. AI-drafted commentary, checked by me line by line (3 correct, 2 unsupported, 1 incomplete)

## Sources

All inputs come from Costco's own filings and website.

- Costco Form 10-K, fiscal year ended August 30, 2026 (SEC accession 0000909832-26-000093): https://www.sec.gov/Archives/edgar/data/909832/000090983226000093/cost-20260830.htm
- Costco Form 10-K, fiscal year ended August 31, 2025 (SEC accession 0000909832-25-000101): https://www.sec.gov/Archives/edgar/data/909832/000090983225000101/cost-20250831.htm
- Costco press release, September 24, 2026: https://investor.costco.com/news/news-details/2026/Costco-Wholesale-Corporation-Reports-Fourth-Quarter-and-Fiscal-Year-2026-Operating-Results/default.aspx

## My assumptions (not from any filing)

- Share of capex that goes to new warehouses: 50%, tested at 35% and 65%
- Share of the normal margin earned in years 1, 2 and 3: 40%, 70% and 90%
- Hurdle rate: 10% after tax

## Files

- [YOUR NOTEBOOK FILE NAME].ipynb: the full model, run top to bottom in Google Colab
- costco_capital_allocation.xlsx: model output used for the dashboard
- costco_ai_review_log.xlsx: the AI statements and my verdict on each

Data is illustrative of public filings and is not investment advice.
