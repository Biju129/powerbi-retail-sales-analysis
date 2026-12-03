# Business Findings — Retail Sales & Profitability Analysis

## 1. Summary

This Power BI report analyses retail sales, profit, discounting, product categories, sub-categories, and regional performance.

The dashboard reports **total sales of 2,297,200.86**, **total profit of 286,397.02**, an **overall profit margin of 12%**, and an **average discount of 16%**.

The main takeaway is that strong sales do not automatically translate into strong profitability. Performance should be evaluated using sales, profit, profit margin, and discount together.

> **Scope note:** The findings below are based on the dashboard screenshot and the investigative answers recorded during the learning assessment. Values are shown as displayed or reported in that work. They should be rechecked against the Power BI model before being used for business decisions.

## 2. Key Performance Indicators

| KPI | Dashboard value |
|---|---:|
| Total Sales | 2,297,200.86 |
| Total Profit | 286,397.02 |
| Overall Profit Margin | 12% |
| Average Discount | 16% |
| Total Orders | 5,009 |

## 3. Findings by Business Question

### 3.1 Which product sub-category generated higher sales: Tables or Bookcases?

- Tables generated approximately **206,965** in sales.
- Bookcases generated approximately **114,880** in sales.
- Tables therefore generated approximately **92,085 more sales** than Bookcases.

**Business interpretation:** Tables were the stronger of these two sub-categories by sales. Sales volume alone is not enough to determine which one contributes more profit, so profit and profit margin should be compared alongside revenue.

### 3.2 What does the discount comparison show?

The assessment recorded these average discount values:

| Sub-category | Average discount |
|---|---:|
| Bookcases | 21% |
| Tables | 26% |

Tables had the higher average discount in this comparison.

**Business interpretation:** The earlier observation that Bookcases had the higher discount does not match these recorded values. Based on the figures above, Tables were discounted more heavily on average. Check the visual's filters and aggregation if the dashboard appears to show a different comparison.

### 3.3 Which category performed best by sales?

The category sales visual shows **Technology** as the leading category, followed by **Furniture** and **Office Supplies**.

The category KPI table displays:

| Category | Total Sales | Total Profit | Average Discount | Profit Margin |
|---|---:|---:|---:|---:|
| Furniture | 741,499.80 | 18,451.27 | 17% | 2% |
| Office Supplies | 719,047.03 | 122,490.80 | 16% | 17% |
| Technology | Category chart indicates the highest sales | Category chart indicates the highest profit | 13% | 17% |

**Business interpretation:** Technology leads the category sales and profit visuals. Furniture has a much lower displayed profit margin than the other two categories, despite having the highest average discount of the three categories.

*Note: The Technology sales and profit figures are not fully visible in the screenshot's KPI table, so they are not estimated here.*

### 3.4 Which category generated the most profit?

The profit-by-category chart shows:

1. Technology — highest total profit.
2. Office Supplies — second-highest total profit.
3. Furniture — lowest total profit.

**Business interpretation:** Technology and Office Supplies are the strongest categories by profit in the displayed report. Furniture deserves a closer review because its displayed profit margin is only 2%.

### 3.5 Which region contributed the most sales?

The regional sales chart shows:

- West: approximately **725.46K** (31.58%)
- East: approximately **678.78K** (29.55%)
- Central: approximately **501K** (about 21.8%)
- South: approximately **391.72K** (17.05%)

**Business interpretation:** West contributed the largest share of sales, while South contributed the smallest share. Regional strategies could be explored to understand what drives the West's stronger performance and whether there are opportunities to improve the South's results.

### 3.6 What does the discount-versus-sales visual tell us?

The dashboard includes a scatter plot comparing average discount and sales by product name and category.

**Business interpretation:** The visual is useful for spotting product-level patterns and unusual observations. However, the chart alone does not establish that discounts cause sales or profit to increase or decrease. A more reliable conclusion would require comparing profit and margin across discount bands while controlling for product and order mix.

## 4. Important Profitability Clarification

During the assessment, a **-9% profit margin** was recorded in an answer about the Tables sub-category. This should not be described as the overall business profit margin.

The dashboard's KPI table shows:

- Overall profit margin: **12%**
- Furniture profit margin: **2%**
- Office Supplies profit margin: **17%**
- Technology profit margin: **17%**

Keep the sub-category finding separate from the overall and category-level metrics. Confirm the exact Tables row and its filter context in Power BI before publishing that -9% figure as a definitive sub-category result.

## 5. Business Recommendations

1. **Review Furniture profitability.** Its displayed 2% margin is substantially below Office Supplies and Technology. Investigate product-level costs, discounts, and low-margin items.
2. **Evaluate discount effectiveness.** Compare profit margin and profit per order across discount ranges rather than judging discounts using sales alone.
3. **Investigate the Tables sub-category.** Tables generated higher sales than Bookcases, but the assessment recorded a -9% margin for Tables. Verify this measure and determine whether high discounting or costs are contributing to the result.
4. **Review Bookcases separately.** Bookcases generated lower sales than Tables. Compare their profit, margin, and average discount before deciding whether to change pricing or promotions.
5. **Study regional differences.** Examine why West leads sales and identify potential growth opportunities in South.
6. **Track a balanced set of KPIs.** Monitor sales, profit, profit margin, average discount, and order volume together.

## 6. Limitations and Next Steps

- The screenshot does not expose every row in the sub-category table; some values are hidden by the visual's scroll area.
- The Technology row's exact sales and profit values are not fully legible in the screenshot's KPI table.
- The recorded -9% Tables margin needs confirmation against the underlying Power BI measure and filter context.
- The discount-versus-sales scatter plot is descriptive and does not prove causation.
- Further analysis should validate the measures, inspect product-level loss-makers, and compare profitability across discount bands.

## 7. Skills Practised

- Power BI dashboard development
- Data visualization and chart interpretation
- KPI analysis
- Category, sub-category, and regional comparisons
- Discount and profitability analysis
- Business interpretation and recommendation writing

---

**Project:** Retail Sales & Profitability Analysis  
**Tool:** Microsoft Power BI  
**Status:** Learning project — findings may be refined as the analysis develops.
