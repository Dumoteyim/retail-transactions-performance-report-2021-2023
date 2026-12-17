# Data dictionary and metric specification

The original article does not provide a transaction-level file or a formal source schema. This document describes fields that a suitable retail transaction dataset would need; it does not assert that these fields were present in the author's data.

## Suggested transaction-level fields

| Field | Suggested type | Description and validation |
|---|---|---|
| `transaction_id` | string | Unique transaction-line key; verify uniqueness at the declared row grain. |
| `order_id` | string | Order identifier used for distinct order counts. |
| `transaction_date` | date/time | Timestamp for period, weekday, and monthly analysis; validate timezone and date range. |
| `customer_id` | string | Stable customer identifier; avoid relying on name alone for distinct counts. |
| `customer_name` | string | Display label; protect personal information where needed. |
| `product_id` | string | Stable product identifier. |
| `product_name` | string | Product label. |
| `product_group` | string | Standardized product category/group. |
| `quantity` | numeric | Units on the line; specify treatment of negative return quantities. |
| `unit_price` | numeric | Per-unit list or transaction price; clarify discounts and currency. |
| `discount_amount` | numeric | Discount at line or order level; avoid double counting. |
| `tax_amount` | numeric | Tax component; explicitly include or exclude from revenue measure. |
| `payment_method` | categorical | Standardized payment type. |
| `location` | categorical | Store, city, or other geographic grain; preserve an explicit unknown state. |
| `order_status` | categorical | Status used to exclude cancellations or identify returns/refunds. |
| `currency` | string | Currency code for monetary values; convert only with documented rates and dates. |

## Suggested measures

| Measure | Candidate logic | Required decisions |
|---|---|---|
| Revenue | Sum of eligible net line amounts | Tax, discount, refund, currency, cancellations, and returns. |
| Quantity sold | Sum of eligible line quantities | Whether return quantities are negative or separately counted. |
| Orders | Distinct eligible `order_id` | Treatment of cancelled, split, and refunded orders. |
| Customers | Distinct eligible `customer_id` | Period scoping, anonymous buyers, and identity resolution. |
| Products | Distinct `product_id` | Catalogue products versus products purchased. |
| Payment share | Method amount divided by total eligible amount | Whether denominator is gross, net, or a filtered subset. |
| Average order value | Revenue divided by eligible distinct orders | Use compatible revenue and order filters. |

## Validation checks

- Reconcile the five KPI cards to the same reporting period and filter state.
- Confirm payment shares sum to approximately 100% when all payment methods are included.
- Reconcile payment-method amounts to the total under identical definitions and filters.
- Compare the Unknown location amount with null, blank, unmapped, and invalid source locations.
- Verify weekday ordering and month/year boundaries against the calendar table.
- Check that product chart labels and units are visible to users.
