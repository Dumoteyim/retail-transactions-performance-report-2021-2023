# Retail Transactions Performance Report (2021–2023)

**An end-to-end data analytics and business intelligence case study** by [Dumoteyim Abiye-Suku](https://github.com/Dumoteyim).

This repository documents a retail performance dashboard and its reported findings for 2021–2023. It includes the actual dashboard image embedded in the original Medium report, a detailed interpretation of the visible metrics, a reproducible analytical plan, and validation notes.

> **Data availability:** The source transaction-level dataset and dashboard file are not included in the original report. The figures and observations here are transcribed from the published report and visible dashboard. This repository does not claim to reproduce the underlying analysis or provide the original data.

## Dashboard

![Retail transactions performance dashboard, reproduced from the original Medium report](assets/retail-dashboard.png)

*Source: [Retail Transactions Performance Report (2021–2023)](https://medium.com/@dumoaby/retail-transactions-performance-report-2021-2023-16b04aafdd0b), by Dumoteyim Abiye-Suku. The dashboard image is included here for attribution and project documentation.*

## Reported headline indicators

| KPI | Dashboard value | Interpretation |
|---|---:|---|
| Total revenue | $737.91K | Reported retail sales value across the selected period. |
| Total quantity sold | 30K | Reported units sold. |
| Total orders | 600 | Reported order count. |
| Total customers | 250 | Reported customer count. The report does not specify the exact distinct-count definition. |
| Total products | 400 | Reported product count; the report does not clarify whether this is catalogue size or products sold. |

Values are shown as reported in the article. The source does not provide transaction-level records or precise calculation definitions for every KPI.

## Reported dashboard findings

### Sales trend by weekday

The article describes a daily trend that starts relatively high on Monday, falls on Tuesday, recovers toward Thursday, declines toward Saturday, and rises noticeably on Sunday. The dashboard also offers daily and monthly views. The original report recommends validating this pattern against the complete transaction dataset before changing staffing or promotions.

### Payment method distribution

| Payment method | Approximate share shown |
|---|---:|
| Credit card | 42.52% |
| PayPal | 29.81% |
| Gift card | 17.38% |
| Bank transfer | 10.31% |

Credit card and PayPal together represent approximately **72.33%** of the displayed distribution. The article notes that payment dollar amounts visible in the chart do not reconcile with the $737.91K headline revenue. Confirm metric definitions and dashboard filter context before interpreting payment amounts as a revenue breakdown.

### Geographic performance

| Location label | Approximate value shown |
|---|---:|
| Unknown | $66K |
| Hamburg | $31K |
| Helsinki | $30K |
| Paris | $25K |
| Sydney | $23K |

These are approximate chart readings reported by the author. The “Unknown” group is the largest shown and indicates a location-data quality issue worth investigating. The source does not include exact underlying values.

### Product group comparison

The dashboard compares five groups: **Device Toy**, **Product Book Appliance**, **Tool Kitchenware Furniture**, **Stationery Software Book**, and **Furniture Tool Software**. The article describes values between approximately 1.9K and 2.0K. The unit is not clear in the source; confirm whether this is revenue, quantity, or another measure before drawing product decisions.

### Customer ranking

The displayed ranking includes Carlos Costa, Mohamed Murphy, Lucas Smith, Hans Hoffmann, Mateo Clark, Alice Hamar, Ruby Castro, Daniel Johnson, James Ahmed, and Ben Clark. The report describes the leading bar as approximately $14K, with subsequent customers contributing progressively lower amounts. A ranking alone does not establish customer loyalty or profitability.

## Business questions addressed

The dashboard is designed to help stakeholders examine overall sales scale, customer contributions, payment preferences, geographic performance, product performance, and the variation of sales across days and months. Its purpose is to consolidate these views into one reporting interface for management review.

## Recommended analytical workflow

The source article describes an illustrative analysis workflow. With an authorized transaction dataset, it can be implemented as follows:

1. **Profile the source:** inspect field names, data types, date coverage, row counts, nulls, duplicate candidates, and category consistency.
2. **Define business rules:** document treatment of cancellations, refunds, discounts, tax, currency, returns, and order status before computing revenue.
3. **Clean with traceability:** investigate missing location values; standardize payment labels; only remove duplicates after confirming transaction identity.
4. **Transform fields:** derive year, month, weekday, and transaction revenue where source fields support the calculation. Create documented distinct counts for orders, customers, and products.
5. **Model the analysis:** keep transaction facts separate from customer, product, date, payment, and location dimensions where appropriate.
6. **Validate measures:** reconcile totals across the source, model, filters, and dashboard. Check units, currencies, date boundaries, and filter context.
7. **Visualize and communicate:** present KPI cards, time trends, payment mix, geography, product groups, and customer rankings with labels and definitions.

### Example metric definitions to confirm

The source report does not provide formal calculation expressions. These definitions are a suggested starting point and must be matched to the actual data and business rules:

- **Net sales / revenue:** sum of eligible transaction line value after explicitly defined discounts, returns, taxes, and cancellations.
- **Quantity sold:** sum of eligible line-item quantities, with returns handled consistently.
- **Orders:** distinct eligible order identifiers.
- **Customers:** distinct customer identifiers for the selected period.
- **Products:** clarify whether this means distinct products in the catalogue or distinct products purchased.
- **Average order value:** net sales divided by eligible distinct orders.
- **Revenue per unit:** net sales divided by units sold, where the denominator is meaningful.

## Interpretation and recommended actions

- **Investigate missing locations.** Trace the approximately $66K associated with “Unknown” to its source fields and improve required-field validation or mapping rules.
- **Monitor payment operations.** Given the displayed card and PayPal shares, review processing cost, authorization failures, chargebacks, and checkout completion by method.
- **Validate weekly demand.** Compare weekday patterns across years, months, locations, and order counts before adjusting staffing or promotion calendars.
- **Improve product analysis.** Combine product revenue with units, margin, returns, and inventory to distinguish high-volume products from high-profit products.
- **Extend customer analysis.** Use repeat-purchase rates, frequency, recency, and customer lifetime value alongside revenue rankings before designing retention offers.
- **Review performance regularly.** Track revenue, orders, customers, products, payment mix, and location coverage monthly, with definitions held constant over time.

## Data quality and interpretation notes

1. **No raw data:** transaction-level records are not supplied in the article, so the reported calculations cannot be independently reproduced from this repository.
2. **Payment reconciliation:** the report explicitly flags a mismatch between visible payment-method dollar amounts and headline revenue.
3. **Approximate chart readings:** geographic figures and some customer/product values are approximate readings, not exact downloadable data.
4. **Unspecified units:** product chart values need a confirmed measurement definition.
5. **Ambiguous counts:** the report does not state whether “products” means catalogue products or products sold, or give the precise customer-count logic.
6. **Illustrative business scenario:** the article states the retailer scenario is illustrative and is not a verified account of a named business.

## Repository contents

```text
.
├── README.md
├── REPORT.md
├── DATA_DICTIONARY.md
├── LICENSE
└── assets/
    └── retail-dashboard.png
```

## Reuse and attribution

The dashboard image is from the original article linked above. Please retain attribution to Dumoteyim Abiye-Suku and consult the original Medium publication for its content and any applicable reuse terms. The repository documentation is provided under the license in `LICENSE`; that license does not grant additional rights to third-party material such as the dashboard image.

## Source

Dumoteyim Abiye-Suku, [“Retail Transactions Performance Report (2021–2023)”](https://medium.com/@dumoaby/retail-transactions-performance-report-2021-2023-16b04aafdd0b).
