# The Profit Leak | Sales Profitability & Discount Effectiveness

A two-page Power BI report built for the **FP20 Analytics x ZoomCharts Challenge 43**. It follows one question: *we are selling plenty, so where is the profit going, and are discounts and campaigns worth it?*

> **Live report:** [The Profit Leak | Sales Profitability & Discount Effectiveness](https://app.powerbi.com/view?r=eyJrIjoiOGI4MGQ2NWItZjEzYS00NGQwLWE1OTYtMWI2ZmE1N2UwYTU5IiwidCI6IjQ2NTRiNmYxLTBlNDctNDU3OS1hOGExLTAyZmU5ZDk0M2M3YiIsImMiOjl9)

> **Author:** Crystal | [LinkedIn](https://www.linkedin.com/in/crystal-andrea-dsouza-641196286)

Page 1: Profit Overview <img width="1674" height="936" alt="image" src="https://github.com/user-attachments/assets/9c698582-0ccc-42e3-8bfc-ff55570c3108"/>

Page 2: Discounts & Campaigns <img width="1674" height="933" alt="image" src="https://github.com/user-attachments/assets/eda10910-3001-44e2-a99b-d01b28c803b9"/>

---

## Key findings

| Finding | Number |
|---|---|
| Gross sales to contribution profit | €1.65M to €197.5K |
| Profit kept from every €100 of gross sales | about €12 |
| Overall contribution margin (CM %) | 16.1% |
| Electronics share of net sales / of profit | about 53% / under 4% |
| Weakest product | Air Notebook, loses €24,777 |
| Margin with under 10% discount | 33.0% |
| Margin at 20%+ discount | -12.4% |
| Share of sale lines that lose money | 18.5% |
| Best / worst campaign | Christmas €49,521 / Black Friday -€28,807 |

These are descriptive results from the challenge data. They show patterns, not proof that a discount or campaign caused a result.

---

## About the dataset

Synthetic retail data supplied by the challenge. It covers **only the October to January holiday windows** of three seasons (2023/24, 2024/25, 2025/26), so comparisons use **HolidaySeason**, not calendar year.

| Table | Contents |
|---|---|
| `FactSalesTable` | 7,735 sale lines across 5,406 orders: units, list price, discount, returns, costs, channel, customer segment and profit columns |
| `DimProductTable` | 4 categories, 8 subcategories, 8 brands, 16 products, reference prices and costs |
| `DimCampaignTable` | Black Friday, Cyber Monday, Christmas, New Year and non-campaign trading, with dates and spend |
| `DimLocationTable` | 8 European cities with country, region and coordinates |
| `DimDateTable` | Calendar with holiday season, month and sort columns |

---

## Data model

A star schema with one fact table and four dimensions. All relationships are **many-to-one, single direction**.

<img width="920" height="724" alt="image" src="https://github.com/user-attachments/assets/1cc12120-90a3-450c-b9b0-8c346e02bee8" />


Supporting tables with no relationships:

- `key_measures`: holds every measure, organised in display folders
- `Profit Steps`: feeds the waterfall
- `Metric Selector` and `View By`: field parameters

**Data prep note:** `AllocatedCampaignSpendEUR`, `UnitCostEUR` and `GrossCOGSEUR` must be **Decimal number**. As whole numbers they round away the cents and the campaign totals drift (spend becomes €81.6K instead of €81,528).

---

## Calculated columns and groupings

| Column | Table | Purpose |
|---|---|---|
| `Discount Depth` (+ `Discount Depth Sort`) | Fact | Groups discount bands into No discount, Light, Deep and Extreme |
| `Line Result` | Fact | Profitable or loss-making sale line |
| `Trading Period` | Campaign | Campaign or regular trading |
| `Price Tier` (+ sort) | Product | Budget, Mid or Premium by list price |
| `Margin Tier` | Product | Loss/Thin, Moderate or Strong by overall margin |
| `Season Month Sort` | Date | Orders months October, November, December, January |

---

## Measures

All measures live in `key_measures`, in display folders. Euro measures use `€#,0` and percentages use `0.0%`.

Click a folder to expand it.

<details>
<summary><b>01 Sales</b> (3 measures)</summary>

| Measure | What it does |
|---|---|
| `Gross Sales` | Total sales at list price before discounts |
| `Net Sales` | Sales after discounts and refunds |
| `Trading Days` | Number of distinct sale dates in view |

</details>

<details>
<summary><b>02 Profitability</b> (10 measures)</summary>

| Measure | What it does |
|---|---|
| `Contribution Profit` | Profit after all costs and campaign spend |
| `Gross Profit` | Net sales minus net COGS |
| `CM %` | Contribution profit as a share of net sales |
| `Gross Margin %` | Gross profit as a share of net sales |
| `CM % vs Prior Season` | Margin change against the previous season, same months |
| `Profit per Trading Day` | Contribution profit divided by trading days |
| `Loss Lines %` | Share of sale lines with negative profit |
| `Profit Step Value` | Value for each step of the waterfall |
| `Waterfall Change` | Step values for the waterfall bars |
| `Waterfall Total` | Value for the final total bar |

</details>

<details>
<summary><b>03 Costs</b> (4 measures)</summary>

| Measure | What it does |
|---|---|
| `Net COGS` | Cost of goods sold after returns recovery |
| `Fulfilment Cost` | Picking, packing and shipping cost |
| `Payment Fees` | Payment processing fees |
| `Return Handling Cost` | Cost of handling returned items |

</details>

<details>
<summary><b>04 Discounts & Returns</b> (5 measures)</summary>

| Measure | What it does |
|---|---|
| `Discount Amount` | Total discount given in euros |
| `Weighted Discount %` | Discount amount divided by gross sales |
| `Refunds` | Money refunded on returns |
| `Refund % of Sales` | Refunds as a share of sales after discount |
| `Return Rate %` | Returned units divided by units sold |

</details>

<details>
<summary><b>05 Campaigns</b> (3 measures)</summary>

| Measure | What it does |
|---|---|
| `Campaign Spend` | Campaign cost allocated to sale lines |
| `Profit Before Spend` | Contribution profit with campaign spend added back |
| `Net Sales per Spend EUR` | Campaign net sales per euro of spend (not ROI) |

</details>

<details>
<summary><b>06 Formatting \ Colors</b> (3 measures)</summary>

| Measure | What it does |
|---|---|
| `Margin Colour` | Red, amber or green by margin level |
| `Profit Colour` | Green or red by profit sign |
| `CM Change Colour` | Green or red by margin change |

</details>

<details>
<summary><b>06 Formatting \ Titles & Labels</b> (12 measures)</summary>

| Measure | What it does |
|---|---|
| `Title Page 1` | Dynamic page 1 headline |
| `Title Page 2` | Dynamic page 2 headline |
| `CM Change Label` | Margin change text for the KPI card |
| `Strongest Product Title` | Top product by profit |
| `Weakest Product Title` | Bottom product by profit |
| `Waterfall Title` | Share of sales kept and the biggest leak |
| `Season Title` | Best margin season or month |
| `Map Title` | Top sales city and lowest margin city |
| `Discount Band Title` | Margin at low vs high discount |
| `Donut Title` | Category with the weakest margin and its discount share |
| `Campaign Title` | Best and worst campaign |
| `Explore Title` | Selected metric and breakdown |

</details>

### Core logic

```DAX
Contribution Profit = SUM ( FactSalesTable[ContributionProfitEUR] )

CM % = DIVIDE ( [Contribution Profit], [Net Sales] )

Weighted Discount % = DIVIDE ( [Discount Amount], [Gross Sales] )

Profit Before Spend = [Contribution Profit] + [Campaign Spend]

Profit per Trading Day = DIVIDE ( [Contribution Profit], [Trading Days] )
```

The profit bridge is: **Gross sales - discounts - refunds - net COGS - fulfilment - payment fees - return handling - campaign spend = contribution profit.**

### Season-on-season comparison

`CM % vs Prior Season` compares the latest season in view with the one before it, for the same months.

```DAX
CM % vs Prior Season =
VAR s = CALCULATE ( MAX ( DimDateTable[HolidaySeasonSort] ), FactSalesTable )
VAR CurrentCM =
    CALCULATE ( [CM %], REMOVEFILTERS ( DimDateTable ),
        VALUES ( DimDateTable[Month] ), DimDateTable[HolidaySeasonSort] = s )
VAR PriorCM =
    CALCULATE ( [CM %], REMOVEFILTERS ( DimDateTable ),
        VALUES ( DimDateTable[Month] ), DimDateTable[HolidaySeasonSort] = s - 1 )
RETURN
    IF ( NOT ISBLANK ( PriorCM ), CurrentCM - PriorCM )
```

### Waterfall

`Profit Steps` is a small table of nine steps. `Profit Step Value` returns the matching measure for each step, with deductions as negatives. `Waterfall Change` and `Waterfall Total` split the values so the visual can draw the final bar as a total.

---

## Dynamic titles

Every headline is a measure, so it changes with slicers and clicks. This replaces static chart names with the point of the chart.

| Chart | Example output |
|---|---|
| Page title | `All Categories \| All Seasons: €197,519 profit at 16.1% margin` |
| Waterfall | `€12 kept from every €100 \| Top leak after COGS: Discounts` |
| Product chart | `Strongest: Puffer Jacket \| 11% of sales, 16% of profit` (weakest shown in the subtitle) |
| Season chart | `Best margin season: 2025/26 (19.0%)` |
| Map | `Top sales: Berlin \| Lowest margin: Berlin (8.8%)` |
| Discount band chart | `Margin: 33.0% under 10% off vs -12.4% at 20%+ off` |
| Donut | `Electronics takes 43% of discounts at 1.1% margin` |
| Campaign chart | `Best: Christmas €49,521 \| Worst: Black Friday -€28,807` |

Most titles follow one pattern: `ADDCOLUMNS` to score each item, `TOPN` to pick the best or worst, and `CONCATENATEX` to turn it into text.

---

## Field parameters

Two parameters power the "Explore" chart on page 2:

- **Metric Selector:** Net Sales, Profit, CM %, Discount %, Return %
- **View By:** Category, Brand, Country, Channel, Segment, Campaign Type

The viewer chooses both the measure and the breakdown without leaving the page.

---

## Report pages

### Page 1: Profit Overview
*Where does the money go?*

| Visual | ZoomCharts visual | What it shows |
|---|---|---|
| KPI cards | Power BI cards | Net Sales, Contribution Profit, CM % with change vs prior season, Weighted Discount %, Return Rate % |
| Where the money goes | Drill Down Waterfall PRO | Gross sales down to contribution profit |
| Profit by product | Drill Down Combo Bar PRO | Profit by category, then subcategory, then product |
| Sales and margin by season | Drill Down Combo PRO | Net sales (columns) and CM % (line), drilling into months |
| Sales by city | Drill Down Map PRO | Net sales by city |

Slicers: Season, Country, Channel.

### Page 2: Discounts & Campaigns
*Are discounts and campaigns worth it?*

| Visual | ZoomCharts visual | What it shows |
|---|---|---|
| KPI cards | Power BI cards | Discount Amount, Campaign Spend, Profit per Trading Day, Loss Lines % |
| Discount band chart | Drill Down Combo PRO | Net sales and CM % by discount band |
| Where discounts go | Drill Down Donut PRO | Discount amount by category, subcategory and product |
| Campaign results | Drill Down Combo Bar PRO | Contribution profit by campaign type and name (campaign trading only) |
| Explore chart | Drill Down Combo Bar PRO | Driven by the two field parameter slicers |

Slicers: Season, Category, Discount Depth.

---

## Design and build techniques

- **ZoomCharts Drill Down PRO visuals** for drill-down and cross-chart filtering
- **Custom dark theme** (navy, orange, purple, yellow, with green for profit and pink-red for loss) saved as a Power BI theme JSON
- **Layout on a fixed 1920 x 1080 canvas** with set positions, sizes and consistent gaps
- **Page navigator** and **bookmark reset buttons** on each page
- **Conditional colours** driven by measures (`Margin Colour`, `Profit Colour`, `CM Change Colour`)
- **TMDL view** to organise measures into folders and apply formats to many measures at once
- **Custom canvas background image** designed for the report

---

## Run it yourself

1. Download the dataset from the challenge page and open the `.pbix`.
2. Install the ZoomCharts Drill Down PRO visuals from AppSource and apply a ZoomCharts licence.
3. Check the three decimal columns noted under **Data model**.

> **Licence key:** the theme file may contain a personal ZoomCharts licence key. Remove that entry before publishing the theme or any file from this repository.

---

## Repository structure

```
/
├── README.md
├── ProfitLeak.pbix
├── theme/
│   └── Profit_Leak_Dark_Theme.json   (licence key removed)
├── tmdl/
│   └── key_measures.tmdl
├── images/
│   ├── page1.png
│   └── page2.png
└── data/                             (only if the challenge terms allow sharing)
```

---

## Acknowledgements

Thank you to **FP20 Analytics** and **ZoomCharts** for the challenge, and to everyone in the community who makes these challenges worth doing.

#PowerBI #ZoomCharts #FP20Analytics #DAX #TMDL
