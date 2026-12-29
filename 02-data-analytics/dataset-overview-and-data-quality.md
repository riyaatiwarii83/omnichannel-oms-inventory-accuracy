# Dataset Overview and Data Quality Assessment

## 1. Document Overview

| Attribute | Details |
|---|---|
| Project | Northstar Retail – Omnichannel OMS Inventory Accuracy |
| Document | Dataset Overview and Data Quality Assessment |
| Dataset Type | Synthetic |
| Records | 12,000 orders |
| Analysis Period | 1 September – 29 November 2026 |
| Status | Completed – Initial Data Profiling |
| Version | 1.0 |

## 2. Dataset Purpose

The dataset was created to simulate order and inventory-related operational data for a fictional omnichannel retail business.

It supports the investigation of inventory mismatch cancellations, inventory synchronisation delays, stock availability and fulfilment performance.

The dataset is synthetic and does not contain actual customer, company or operational data.

## 3. Dataset Structure

The primary dataset contains 20 columns covering order details, sales channels, inventory information and fulfilment outcomes.

| Column | Description |
|---|---|
| order_id | Unique order identifier |
| order_date | Date on which the order was placed |
| sales_channel | Website, Mobile App or Physical Store |
| fulfilment_location | Location responsible for fulfilment |
| customer_region | Customer's geographical region |
| sku_id | Product identifier |
| product_category | Category of the ordered product |
| quantity | Number of units ordered |
| unit_price_inr | Price per unit in INR |
| order_value_inr | Total order value in INR |
| fulfilment_type | Fulfilment method |
| payment_method | Payment method used |
| inventory_at_checkout_units | Recorded inventory at checkout |
| inventory_at_fulfilment_units | Recorded inventory at fulfilment |
| inventory_sync_delay_minutes | Inventory synchronisation delay |
| Sync Delay Range | Categorised synchronisation delay |
| order_status | Fulfilled or Cancelled |
| cancellation_reason | Reason for cancellation |
| promised_delivery_days | Promised delivery timeline |
| actual_delivery_days | Actual delivery timeline |

## 4. Dataset Profile

### 4.1 Order Distribution

| Metric | Value |
|---|---:|
| Total Orders | 12,000 |
| Fulfilled Orders | 11,040 |
| Cancelled Orders | 960 |
| Overall Cancellation Rate | 8% |

### 4.2 Sales Channel Distribution

| Sales Channel | Orders |
|---|---:|
| Website | 5,361 |
| Mobile App | 4,845 |
| Physical Store | 1,794 |
| **Total** | **12,000** |

### 4.3 Fulfilment Location Distribution

| Fulfilment Location | Orders |
|---|---:|
| Indore DC | 3,311 |
| Mumbai DC | 3,018 |
| Bengaluru DC | 2,606 |
| Delhi Store | 1,670 |
| Pune Store | 1,395 |
| **Total** | **12,000** |

### 4.4 Product Category Distribution

| Product Category | Orders |
|---|---:|
| Apparel | 5,652 |
| Footwear | 3,069 |
| Accessories | 2,065 |
| Home | 1,214 |
| **Total** | **12,000** |

## 5. Data Quality Assessment

The following initial validation checks were performed on the dataset.

| Validation Check | Result | Assessment |
|---|---|---|
| Total record count | 12,000 | Passed |
| Order ID uniqueness | 12,000 distinct IDs | Passed |
| Duplicate order IDs | None identified | Passed |
| Date range | 1 September – 29 November 2026 | Passed |
| Sales channel distribution | Three defined channels | Reviewed |
| Fulfilment location distribution | Five defined locations | Reviewed |
| Order status distribution | Fulfilled and Cancelled | Reviewed |
| Inventory discrepancy calculations | Formula-based analysis prepared | Reviewed |

## 6. Inventory-Related Data Validation

The inventory discrepancy analysis compares recorded inventory at checkout with recorded inventory at fulfilment.

The following calculated measures were used:

### Inventory Difference

Inventory Difference = Inventory at Checkout − Inventory at Fulfilment

### Stock Shortfall

Stock Shortfall = MAX(0, Order Quantity − Inventory at Fulfilment)

### Stock Sufficiency

An order is classified as having sufficient fulfilment stock when:

Inventory at Fulfilment ≥ Order Quantity

Otherwise, it is classified as having insufficient fulfilment stock.

### Observed Results

| Metric | Result |
|---|---:|
| Inventory Mismatch Cancellations | 336 |
| Mismatch Cancellations with Lower Fulfilment Inventory | 336 |
| Mismatch Cancellations with Insufficient Fulfilment Stock | 336 |
| Total Calculated Stock Shortfall | 425 units |
| Average Stock Shortfall per Order | 1.26 units |
| Maximum Stock Shortfall | 3 units |

These findings describe the synthetic dataset and do not independently establish why inventory decreased between checkout and fulfilment.

## 7. Data Preparation and Analytical Considerations

The following preparation activities were undertaken:

- Reviewed the dataset structure and available fields.
- Established the reporting period and record count.
- Checked order ID uniqueness.
- Categorised inventory synchronisation delays into defined ranges.
- Created formula-based inventory discrepancy calculations.
- Calculated stock shortfalls using order quantity and fulfilment inventory.
- Prepared aggregated views for cancellation, channel, location and synchronisation analysis.

## 8. Data Limitations

The following limitations should be considered when interpreting the findings:

1. The dataset is entirely synthetic.
2. Inventory snapshots do not establish the exact sequence of stock movements.
3. Synchronisation delay and cancellation patterns show associations, not proven causation.
4. The dataset does not contain actual OMS event logs or reservation audit trails.
5. Business rules and operational assumptions require stakeholder validation.
6. Initial profiling does not establish that every field is complete or free from all possible data-quality issues.

## 9. Conclusion

The dataset provides a structured foundation for analysing order cancellations and inventory-related fulfilment challenges in a fictional omnichannel retail environment.

The initial profiling identified 12,000 distinct orders, with 960 cancellations. Inventory mismatch accounts for 336 cancellations, making it an important area for further investigation.

The next stage of analysis will examine cancellation patterns across sales channels, fulfilment locations and inventory synchronisation delay categories.

## 10. Disclaimer

This dataset and its findings are created exclusively for portfolio and educational purposes. All business scenarios, records and results are simulated. No actual company systems, customer records or proprietary operational information have been used.
