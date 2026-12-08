# Key Insights

## How these figures were produced

Every number below was calculated **directly from the raw CSV files** in `data/raw/`, using the same logic as the model's DAX measures:
revenue = units × `Product_Price`, COGS = units × `Product_Cost`, profit = revenue − COGS, profit per store = profit ÷ stores with sales.
They were **not** read from the Power BI report. Before you present them, check them against the dashboard in Power BI Desktop.

Monetary values are in **USD**, as stated in the source data dictionary. The PBIP model formats them as USD ($).

> **Period caveat:** the data covers **1 Jan 2022 – 30 Sep 2023**. 2023 is only 9 months long, so full-year totals are not comparable.
> Year-over-year comparisons below use **Jan–Sep 2022 vs Jan–Sep 2023**.

---

## 1. Headline KPIs (full period)

| KPI | Value |
|---|---:|
| Total Revenue | 14,444,572.35 |
| Total COGS | 10,430,543.35 |
| Gross Profit | 4,014,029.00 |
| Gross Profit Margin | 27.79% |
| Units Sold | 1,090,565 |
| Transactions (sales rows) | 829,262 |
| Active Stores | 50 |
| Profit per Store | 80,280.58 |
| Out-of-Stock Rate (inventory snapshot) | 4.83% (77 of 1,593 store × product records) |

## 2. Growth with shrinking margin (Jan–Sep comparison)

| Metric | Jan–Sep 2022 | Jan–Sep 2023 | Change |
|---|---:|---:|---:|
| Revenue | 5,320,115.85 | 6,962,074.27 | **+30.9%** |
| Gross Profit | 1,572,037.00 | 1,824,242.00 | **+16.0%** |
| Units Sold | 384,415 | 541,073 | +40.8% |
| Gross Profit Margin | 29.55% | 26.20% | **−3.35 pp** |

**Finding:** revenue and volume grew strongly, but profit grew only about half as fast as revenue.
Every month of 2023 (margin range 25.3%–27.5%) had a lower margin than every month of 2022 (range 27.8%–32.5%).

**Implication:** the business is scaling volume at the cost of profitability per dollar sold.

## 3. Product-mix shift explains the margin decline

| Category | Revenue Jan–Sep 2022 | Revenue Jan–Sep 2023 | Revenue change | Margin 2022 → 2023 (Jan–Sep) |
|---|---:|---:|---:|---|
| Art & Crafts | 511,146.27 | 1,798,723.38 | **+251.9%** | 28.30% → 26.71% |
| Toys | 2,019,769.99 | 2,305,914.45 | +14.2% | 21.95% → 20.40% |
| Sports & Outdoors | 841,765.18 | 1,052,931.70 | +25.1% | 21.97% → 23.81% |
| Games | 829,956.68 | 998,192.68 | +20.3% | 31.54% → 29.61% |
| Electronics | 1,117,477.73 | 806,312.06 | **−27.8%** | **48.08% → 40.56%** |

**Finding:** growth came mainly from Art & Crafts, a mid-margin category. Electronics, the highest-margin category, lost 27.8% of its revenue and 39.1% of its profit (537,290 → 327,030). Its own margin also fell by 7.5 pp.
Both effects pull the overall margin down.

## 4. Category profitability (full period)

| Category | Revenue | Revenue share | Gross Profit | Profit share | Margin |
|---|---:|---:|---:|---:|---:|
| Toys | 5,093,241.00 | 35.3% | 1,079,527.00 | 26.9% | 21.20% |
| Art & Crafts | 2,705,364.26 | 18.7% | 753,354.00 | 18.8% | 27.85% |
| Electronics | 2,246,771.25 | 15.6% | 1,001,437.00 | 24.9% | **44.57%** |
| Games | 2,226,836.27 | 15.4% | 673,993.00 | 16.8% | 30.27% |
| Sports & Outdoors | 2,172,359.57 | 15.0% | 505,718.00 | 12.6% | 23.28% |

**Finding:** Toys brings in the most revenue but has the lowest margin. Electronics earns 24.9% of all profit from 15.6% of revenue.

## 5. Products

| Product | Category | Gross Profit | Margin |
|---|---|---:|---:|
| Colorbuds | Electronics | 834,944.00 (20.8% of total profit) | 53.37% |
| Action Figure | Toys | 347,748.00 | 37.52% |
| Lego Bricks | Toys | 298,685.00 | **12.50%** (on 2,388,882.63 revenue, 16.5% of total) |
| Deck Of Cards | Games | 252,102.00 | 42.92% |
| Glass Marbles | Games | 187,590.00 | 45.50% |

Lowest-profit products: Classic Dominoes (8,942), Uno Card Game (10,840), Chutes & Ladders (11,487), Teddy Bear (12,832), Monopoly (20,310).

**Finding:** profit depends heavily on one product. Colorbuds alone earns about one-fifth of all gross profit. Lego Bricks is a large revenue item with a thin margin.

## 6. Store location types

| Location | Stores | Gross Profit | Profit share | Profit per Store | Margin |
|---|---:|---:|---:|---:|---:|
| Downtown | 29 | 2,248,728.00 | 56.0% | 77,542.34 | 27.36% |
| Commercial | 12 | 926,864.00 | 23.1% | 77,238.67 | 28.27% |
| Residential | 6 | 460,388.00 | 11.5% | 76,731.33 | 27.80% |
| Airport | 3 | 378,049.00 | 9.4% | **126,016.33** | **29.31%** |

**Finding:** Airport stores earn at least 63% more profit per store than any other location type and have the highest margin. The other three types are almost identical per store (~77k).
The top store overall is *Maven Toys Ciudad de Mexico 2* (Airport, 169,856 profit). The lowest is *Maven Toys Cuernavaca 1* (Downtown, 56,811), roughly 3× lower.

> Only 3 Airport stores exist, so this result rests on a small sample.

## 7. Seasonality

- Highest monthly **profit**: December 2022 (246,078). Highest monthly **revenue**: March 2023 (883,515.64).
- December 2022 revenue (877,203.69) was 33% above November 2022 (661,304.15), which suggests holiday-season demand.
- Revenue dips in late summer: August was the lowest month of 2022 (489,422.73), and August–September were the two lowest months of 2023 (660,877.07 and 658,194.48).

## 8. Inventory availability (snapshot)

| Dimension | Highest out-of-stock rate | Lowest out-of-stock rate |
|---|---|---|
| Category | Toys – 7.38% | Games – 1.81% |
| Location | Residential – 7.57% | Airport – 2.15% |

**Finding:** Toys, the largest revenue category, has the highest share of out-of-stock store × product combinations.

## 9. Basket size

83.1% of transactions are for a single unit (689,023 of 829,262 rows).

---

## Business recommendations

These are analyst recommendations based on the evidence above. They are not results of tested interventions.

1. **Investigate the Electronics decline** (−27.8% revenue, −39.1% profit, Jan–Sep YoY). Electronics is the highest-margin category, so recovering it has the largest effect on overall margin.
2. **Review Art & Crafts pricing and costs.** It drove most of the growth but at a falling margin (28.30% → 26.71%).
3. **Reduce dependence on Colorbuds** (≈21% of profit). Protect its supply, and develop other high-margin products, for example in Games, where Deck Of Cards and Glass Marbles have margins above 40%.
4. **Revisit Lego Bricks pricing or supplier cost**: high revenue at a 12.5% margin.
5. **Prioritise restocking Toys and Residential stores**, which have the highest out-of-stock rates.
6. **Evaluate the Airport format** for expansion. It has the highest profit per store, but the sample is only 3 stores.
7. **Plan inventory and staffing for Q4**, because December is the peak profit month.

## Analytical limitations

- 2023 has only 9 months of data; avoid full-year comparisons.
- Prices and costs are static per product. There is no price history, no discounts and no returns, so price changes cannot explain margin movements. Margin changes here are pure product-mix effects, plus the mix *within* categories.
- `inventory` is a single snapshot with no date, so out-of-stock rates cannot be tracked over time or linked to lost sales.
- No customer, marketing or store-size (sq. ft / staff) data, so no causal conclusions can be drawn.
- The dataset is a fictional retail sample (*Maven Toys*), published for practice and education.
