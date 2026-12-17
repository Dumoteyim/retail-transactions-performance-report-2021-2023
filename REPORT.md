# Retail transactions performance report (2021–2023)

## Purpose and scope

This project documents an interactive business intelligence dashboard intended to summarize retail transaction performance over 2021–2023. The dashboard brings together headline KPIs, a time trend, payment-method shares, geographic comparisons, product-group values, and customer rankings.

The article frames the retailer scenario as illustrative. No transaction-level source file or editable dashboard is included in the publication. This repository therefore records the visible report findings and recommended analytical approach; it does not claim to independently recalculate the values.

## Executive summary

The dashboard reports $737.91K in total revenue, 30K units sold, 600 orders, 250 customers, and 400 products. Its payment chart shows credit cards at 42.52% and PayPal at 29.81%, while the geographic chart assigns approximately $66K to an “Unknown” location group. The source also describes weekday variation and relatively close values among five product groups.

The strongest follow-up priorities are to reconcile payment values with headline revenue, investigate the large unknown-location value, and define the product chart’s unit. Customer rankings and weekday patterns should be used as investigation leads rather than stand-alone evidence for operational decisions.

## KPI register

| Measure | Value in source | What it indicates | Follow-up definition needed |
|---|---:|---|---|
| Total revenue | $737.91K | Overall reported sales value | Gross or net, currency, returns, taxes, discounts, and period filters |
| Quantity sold | 30K | Reported product volume | Whether returns and cancelled lines are included |
| Orders | 600 | Reported order activity | Distinct order key and eligibility criteria |
| Customers | 250 | Reported customer base | Distinct customer key and period logic |
| Products | 400 | Reported product count | Catalogue count or distinct products purchased |

## Visual findings

### Weekly sales trend

The visible daily line is described as relatively strong on Monday, lower on Tuesday, recovering toward Thursday, declining toward Saturday, and rising on Sunday. Monthly analysis is also available in the dashboard. The article recommends validating these patterns with complete data before allocating staffing, inventory, or promotions.

### Payment mix

| Method | Share |
|---|---:|
| Credit card | 42.52% |
| PayPal | 29.81% |
| Gift card | 17.38% |
| Bank transfer | 10.31% |

Credit card and PayPal sum to 72.33% of the displayed mix. The percentages total approximately 100%. The author notes that the visible payment dollar amounts do not reconcile with $737.91K. The underlying measure, slicer state, and aggregation should be checked.

### Geographic values

| Location | Approximate value |
|---|---:|
| Unknown | $66K |
| Hamburg | $31K |
| Helsinki | $30K |
| Paris | $25K |
| Sydney | $23K |

The unknown-location group is larger than every named location shown. Its underlying records should be inspected before using the chart to compare markets.

### Product group values

Five displayed groups—Device Toy; Product Book Appliance; Tool Kitchenware Furniture; Stationery Software Book; and Furniture Tool Software—have values described as approximately 1.9K–2.0K. The source does not clearly identify whether the chart measures revenue, units, or another metric.

### Customer ranking

The visible list includes Carlos Costa, Mohamed Murphy, Lucas Smith, Hans Hoffmann, Mateo Clark, Alice Hamar, Ruby Castro, Daniel Johnson, James Ahmed, and Ben Clark. The leading bar is described as roughly $14K. The chart is a performance ranking, not a direct measure of retention, loyalty, or profitability.

## Recommendations

### Establish trusted metric definitions

Write down the calculation rules for revenue, orders, units, customers, and products. Specify treatment of refunds, returns, discounts, taxes, cancellations, currency conversion, and date filters. Reconcile each dashboard total to a source-level control total.

### Repair location capture

Profile rows assigned to “Unknown.” Determine whether the cause is missing input, inconsistent labels, failed enrichment, or an incomplete mapping. Add validation and monitor location completeness over time.

### Pair revenue with margin and inventory

Product decisions should combine sales value with units, gross margin, stock availability, and returns. Similar chart values alone do not show equivalent profitability or demand.

### Monitor payment cost and reliability

Compare payment method mix with authorization success, failure rates, chargebacks, and processing fees. Use the validated measure and consistent filter context.

### Test customer retention hypotheses

For leading customers, review recency, frequency, repeat purchase rate, and lifetime value. Apply retention offers only after confirming that customer contribution and behavior support them.

### Validate time patterns

Break down weekday and monthly measures by year, location, product, and order count. Confirm that apparent spikes are not caused by filter selections, missing dates, or unusually large transactions.

## Data preparation plan

1. Inspect the source schema, date range, row grain, and unique keys.
2. Quantify missingness, duplicate candidates, outliers, and inconsistent categories.
3. Agree business rules for order status, refunds, discounts, and tax.
4. Standardize payment and location dimensions without erasing source values.
5. Derive calendar fields from validated transaction timestamps.
6. Build measures with documented filters and aggregation logic.
7. Reconcile results across raw data, transformed tables, and dashboard visuals.
8. Keep a change log for data cleaning and metric revisions.

## Limitations

This report depends on a published dashboard image and the accompanying Medium article. The raw transaction data, dashboard source file, exact chart values, full filter context, currency specification, and calculation definitions are not available in the article. Several visual readings are approximate. The business scenario is explicitly illustrative. These limits prevent independent recalculation and should be resolved before treating chart observations as verified operational results.

## Source and image attribution

Dumoteyim Abiye-Suku, [“Retail Transactions Performance Report (2021–2023)”](https://medium.com/@dumoaby/retail-transactions-performance-report-2021-2023-16b04aafdd0b). The actual dashboard image from the Medium publication is included at [`assets/retail-dashboard.png`](assets/retail-dashboard.png). See `README.md` for attribution and reuse notes.
