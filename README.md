# Financial Performance Review – Power BI Dashboard

A 5-page Power BI report built to answer three business questions on a company's sales and profit data, with a dedicated page for data-quality checks.

> **Dataset:** Microsoft's public *Financial Sample* (700 transactions, 5 countries, 6 products, 5 segments, Sep 2013 – Dec 2014).

![Executive Summary](images/01-executive-summary.jpg)

📄 **[View the full report as PDF](FinancialSample_CaseStudy.pdf)** (no Power BI needed)

---

## ❓ Business Questions

| # | Question | Answer from the data |
|---|---|---|
| Q1 | Which month and year had the most profit? | **December 2014 – $2.03M profit**, followed by Oct 2014 ($1.78M) and Oct 2013 ($1.66M) |
| Q2 | Where is the company seeing the most success? | **France leads on profit ($3.78M)** and **Germany on margin (15.7%)**. The USA has the highest sales ($25.0M) but the lowest margin (12.0%) |
| Q3 | Which product and segment should the company invest in? | **Government segment** earns 67% of all profit at a 21.7% margin; **Paseo** is the top product ($4.80M profit). **Enterprise loses money on every product** (−$0.61M) |

## 📊 Headline Numbers

| Total Sales | Total Profit | Profit Margin | Units Sold | Discount % of Gross Sales |
|---|---|---|---|---|
| $118.7M | $16.9M | 14.2% | 1.13M | 7.2% |

## 🔍 Key Insights

1. **Discounts drive the losses.** All 58 loss-making transactions (−$0.78M) sit in the Medium and High discount bands. Margin drops from 21.9% (no discount) to 17.9% (Low), 14.4% (Medium) and 9.1% (High).
2. **Enterprise needs repricing or exit.** It is the only segment with a negative margin (−3.1%), and it loses money on all six products.
3. **Government is the growth engine.** Two-thirds of profit comes from one segment, which is both a strength and a concentration risk.
4. **The US is a volume market, not a profit market.** It has the highest revenue but the weakest margin of the five countries, so discount policy there is worth reviewing.
5. **Q4 is the strongest season.** The top three profit months all fall in October–December.

---

## 🗂️ Report Pages

| Page | What it shows |
|---|---|
| **Executive Summary** | KPI cards (Sales, Profit, Margin %, Units, Discount %), the answers to Q1–Q3, profit by month, margin by discount band |
| **Q1 – Best Month** | Monthly profit ranking with YoY %, a month × year heatmap, best month highlighted |
| **Q2 – Country Performance** | Profit, sales and margin by country and region, with a region → country scorecard and profit share % |
| **Q3 – Product & Segment** | Product × segment profit matrix (losses in red), product and segment scorecards with recommended actions |
| **Data Quality** | Rows loaded, months covered, formula checks, corrected country values, loss transactions by discount band |

All pages share Year, Country, Segment and Product slicers.

### 📸 Page Screenshots

<details>
<summary><b>Q1 – Best Month</b></summary>

![Q1 – Best Month](images/02-best-month.jpg)

</details>

<details>
<summary><b>Q2 – Country Performance</b></summary>

![Q2 – Country Performance](images/03-country-performance.jpg)

</details>

<details>
<summary><b>Q3 – Product & Segment</b></summary>

![Q3 – Product & Segment](images/04-product-segment.jpg)

</details>

<details>
<summary><b>Data Quality</b></summary>

![Data Quality](images/05-data-quality.jpg)

</details>

## 🛠️ How It Was Built

**Power Query (cleaning)**
- Trimmed headers and fixed data types
- Corrected a misspelled country value (`Germanyyy` → `Germany`), keeping the raw column for audit
- Replaced blank discount bands with `None`
- Added a product status flag

**Data model**
- `financials` fact table plus a dedicated `Date` table (Year, Month, Year-Month), marked as the date table
- A separate `_Measures` table to keep all DAX in one place

**DAX measures (examples)**
- Core: `Total Sales`, `Total Profit`, `Profit Margin %`, `Units Sold`, `Discount %`
- Time intelligence: `Profit YoY %`, `Profit Rank (Month)`, `Best Month Profit`
- Contribution: `Profit Share %`, `Top Country`
- Dynamic text: `Q1 Answer`, `Q2 Answer`, `Q3 Answer`, `Segment Action`, `Product Action`. The written answers update when slicers change.
- Data quality: `Rows Loaded`, `Sales Formula Mismatches`, `Profit Formula Mismatches`, `Country Values Corrected`, `Loss Transactions`

**Design:** a custom report theme, a consistent card layout and highlight colors for the best month and loss cells.

## ✅ Data Quality Checks

| Check | Result |
|---|---|
| Rows loaded | 700 |
| `Sales = Gross Sales − Discounts` | 0 mismatches |
| `Profit = Sales − COGS` | 0 mismatches |
| Country spelling errors | 1 row corrected |
| Loss-making transactions | 58 (−$0.78M) |
| Coverage note | 2013 contains Sep–Dec only, so year totals are not like-for-like |

## ▶️ How to Open

1. Download [`PowerBI_CaseStudy.zip`](PowerBI_CaseStudy.zip) and unzip it
2. Open `FinancialSample_CaseStudy.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. If prompted, point the data source to the included `Financial Sample.xlsx`

No Power BI? Open the [PDF export](FinancialSample_CaseStudy.pdf) instead.

## 🧰 Tools

Power BI Desktop · Power Query · DAX · Data Modeling

---

**Author:** Anil Kumar · [LinkedIn](https://www.linkedin.com/in/anil-prajapat-data)
