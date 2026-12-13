# Commercial Performance: Customer, Sales & Campaign Insights

A four-page Power BI dashboard that shows where a European retailer's sales turn into profit, and where discounts and holiday campaigns give it away.

## Business question
Of €1.65M gross sales, only **€197.5K (11.9%)** became contribution profit. Where does the margin go, and do discounts and campaigns earn their cost?

## Data
- Source: FP20 Analytics Challenge 43 (Sales Profitability & Discount Effectiveness)
- Period: October 2023 to January 2026 (three holiday seasons; 2026 is January only)
- Size: 7,735 sale lines, 5,406 orders, 8 cities, 16 products, 12 campaign events
- Contribution profit is profit **after campaign spend**, not net profit

## Data model
Star schema: one fact table and four dimensions, plus a measures table and small helper tables for the waterfall charts.

| Table | Role |
|---|---|
| `FactSales` | Sale lines: sales, discounts, refunds, costs, campaign spend, contribution profit |
| `DimDate` | Date, season, month, weekend flag |
| `DimProduct` | Product, category, brand, reference price and cost |
| `DimLocation` | City, country, region, coordinates |
| `DimCampaign` | Campaign name, type, objective, dates |
| `Measures` | All DAX measures |

## Dashboard pages
| Page | What it answers |
|---|---|
| **1. Demographics** | Who buys, where, and through which channel? |
| **2. Revenue & Profitability** | How do gross sales become contribution profit? |
| **3. Discount Effectiveness** | Does discounting pay? At what depth does it stop paying? |
| **4. Campaigns** | Which holiday campaigns pay back? |

Every KPI card shows a value, a change against the prior season and a reference label, so each number is read against a benchmark.

## Key findings
- Contribution profit rose **47.2%** in 2025/26 while gross sales fell 3.2%, because weighted discount fell by about 3 percentage points (17.8% in 2024/25 to 14.6% in 2025/26).
- Margin is about 33% with no discount and **turns negative from 20% discount**; the 30–39% band loses 21%.
- Sale lines discounted 20% or more lose **€40.3K**, mostly in Electronics.
- 18.5% of sale lines lose money. For the two laptop products it is above 55%.
- Online earns about 11% margin against about 25% in store.
- Campaigns bring **57% of net sales but only 11% of contribution**.
- Christmas returns about €1.80 per €1 of spend. Black Friday loses about €1.10.

## Recommendations
1. Cap Electronics discounts below 20%.
2. Reset Black Friday and Cyber Monday with targeted, shallower offers.
3. Fix online unit economics (delivery thresholds, discount cap, return fees).
4. Repeat the Christmas approach.
5. Reduce Apparel returns and stage clearance markdowns.

## DAX highlights
```DAX
Weighted Discount % = DIVIDE ( [Discount Amount], [Gross Sales] )   -- never average line-level rates

Contribution Margin % = DIVIDE ( [Contribution Profit], [Net Sales] )

Loss-Making Lines % =
DIVIDE ( COUNTROWS ( FILTER ( FactSales, FactSales[ContributionProfitEUR] < 0 ) ), COUNTROWS ( FactSales ) )

Net Sales Δ % =                                                     -- latest season vs prior season
VAR LS = CALCULATE ( [Net Sales], REMOVEFILTERS ( DimDate ), DimDate[HolidaySeasonSort] = [Latest Season Sort] )
VAR PS = CALCULATE ( [Net Sales], REMOVEFILTERS ( DimDate ), DimDate[HolidaySeasonSort] = [Latest Season Sort] - 1 )
RETURN DIVIDE ( LS - PS, PS )

Contribution per €1 Spend = DIVIDE ( [Contribution Profit], [Campaign Spend] )
```

## Skills shown
Power BI · DAX · Star-schema modelling · Power Query · KPI design · Data storytelling · Pricing and promotion analytics

## Limitations
- Campaign figures describe what happened. There is no control group, so they are not uplift or ROI.
- Findings are associations, not proven causes.
- 2026 covers January only, so compare seasons, not calendar years.

## Repository contents (suggested)
```
├── README.md
├── images/              # dashboard screenshots (one per page)
├── Commercial_Performance_Dashboard.pbix
├── data/                # source workbook (if the licence allows sharing)
└── dax/measures.md      # full measure list
```

## Author
Your name · [LinkedIn](https://www.linkedin.com/) · [Portfolio](https://)
