# Inventory and Synchronisation Analysis – Omnichannel OMS Inventory Accuracy

## 1. Analysis Overview

This document examines inventory discrepancies, stock shortfalls and inventory synchronisation delays in the Northstar Retail case study.

**Dataset:** 12,000 synthetic orders  
**Analysis Period:** 1 September – 29 November 2026

The objective is to understand patterns associated with inventory mismatch cancellations and identify areas for further operational investigation.

## 2. Inventory Discrepancy Analysis

Inventory discrepancies were examined by comparing the recorded inventory at checkout with the recorded inventory at fulfilment.

### Key Findings

| Metric | Result |
|---|---:|
| Inventory Mismatch Cancellations | 336 |
| Orders with Lower Inventory at Fulfilment | 336 |
| Orders with Insufficient Fulfilment Stock | 336 |
| Total Calculated Stock Shortfall | 425 units |
| Average Stock Shortfall per Order | 1.26 units |
| Maximum Stock Shortfall | 3 units |

All 336 inventory mismatch cancellations had lower recorded inventory at fulfilment than at checkout, and insufficient recorded fulfilment stock relative to the order quantity.

### Stock Shortfall Calculation

Stock Shortfall = MAX(0, Order Quantity − Inventory at Fulfilment)

The total calculated shortfall across the 336 affected orders was 425 units.

This represents a calculated inventory gap in the synthetic dataset. It does not establish actual lost sales or prove why inventory decreased.

## 3. Inventory Synchronisation Delay Analysis

Orders were grouped into synchronisation delay categories to examine cancellation patterns.

| Sync Delay Range | Total Orders | Cancelled Orders | Cancellation Rate | Mismatch Cancellations |
|---|---:|---:|---:|---:|
| 0–5 minutes | 324 | 13 | 4.01% | 0 |
| 6–15 minutes | 625 | 31 | 4.96% | 0 |
| 16–30 minutes | 1,001 | 55 | 5.49% | 0 |
| 31–60 minutes | 1,981 | 173 | 8.73% | 56 |
| Above 60 minutes | 8,069 | 688 | 8.53% | 280 |
| **Total** | **12,000** | **960** | **8.00%** | **336** |

### Key Observations

- All 336 inventory mismatch cancellations occurred in orders with synchronisation delays exceeding 30 minutes.
- 280 of the 336 mismatch cancellations occurred in the above-60-minute category.
- Approximately 83.33% of inventory mismatch cancellations were associated with delays exceeding 60 minutes.
- The cancellation rate was 4.01% for orders in the 0–5-minute category, compared with 8.73% in the 31–60-minute category.
- The cancellation rate in the above-60-minute category was 8.53%.

### Interpretation

The data shows an association between longer synchronisation delays and inventory mismatch cancellations.

However, the pattern is not strictly linear: the cancellation rate in the above-60-minute category is slightly lower than in the 31–60-minute category.

The results do not establish that synchronisation delays directly caused the cancellations. Other factors, including stock movements, reservation processes and inventory validation controls, may also contribute.

## 4. Channel-Level Synchronisation Findings

The distribution of inventory mismatch cancellations across synchronisation delay categories was also examined by sales channel.

| Sales Channel | 31–60 Minutes | Above 60 Minutes | Total Mismatch Cancellations |
|---|---:|---:|---:|
| Mobile App | 25 | 117 | 142 |
| Physical Store | 8 | 49 | 57 |
| Website | 23 | 114 | 137 |
| **Total** | **56** | **280** | **336** |

### Observations

- More than 80% of mismatch cancellations in each channel occurred in the above-60-minute category.
- Mobile App recorded 117 mismatch cancellations in this category.
- Website recorded 114.
- Physical Store recorded 49.

These are distributions of mismatch cancellation counts, not channel-level cancellation rates.

## 5. Business Insights

| Finding | Business Implication | Area for Investigation |
|---|---|---|
| 336 mismatch cancellations involved insufficient fulfilment stock | Inventory availability may not be reliably reflected throughout the order journey | Inventory validation and reservation |
| 425 units of calculated stock shortfall | A measurable stock gap exists across affected orders | Stock allocation and inventory movement |
| 83.33% of mismatch cancellations had delays above 60 minutes | Longer delays are an important area to investigate | Synchronisation frequency and monitoring |
| Mismatch cancellations occurred only in delay categories above 30 minutes | Shorter-delay categories showed no mismatch cancellations in this dataset | Validate delay thresholds using operational evidence |

## 6. Proposed Operational Improvements

Based on the analysis and the proposed future-state process, the following improvements are recommended for evaluation:

1. **Inventory Validation:** Validate available inventory before confirming an order.
2. **Stock Reservation:** Introduce reliable stock reservation controls to reduce the possibility of multiple orders being allocated the same stock.
3. **Synchronisation Monitoring:** Monitor inventory synchronisation delays and define appropriate alert thresholds.
4. **Fulfilment Validation:** Revalidate stock availability before fulfilment.
5. **Exception Management:** Record reservation failures and inventory discrepancies for investigation.
6. **Performance Monitoring:** Track inventory mismatch cancellations, stock shortfalls and synchronisation delays.

These are proposed improvements, not implemented or verified system changes.

## 7. Recommended Monitoring KPIs

| KPI | Purpose |
|---|---|
| Inventory Mismatch Cancellation Rate | Track the proportion of orders cancelled due to inventory mismatch |
| Inventory Synchronisation Delay | Monitor the timeliness of inventory updates |
| Stock Reservation Failure Rate | Identify failures during stock allocation |
| Fulfilment Stock Discrepancy Rate | Monitor differences between expected and available stock |
| Inventory Exception Resolution Time | Measure how quickly inventory-related exceptions are addressed |

## 8. Limitations

- The dataset is entirely synthetic.
- Inventory snapshots do not provide a complete record of stock movements.
- Synchronisation delay and cancellation patterns indicate association, not causation.
- Actual OMS event logs and stock reservation audit records are unavailable.
- Proposed improvements have not been tested in a live system.
- Synchronisation thresholds require validation with business and technical stakeholders.

## 9. Conclusion

The analysis identifies inventory mismatch as an important area of concern within the Northstar Retail case study.

A total of 336 cancellations were attributed to inventory mismatch, with a calculated stock shortfall of 425 units.

Additionally, 83.33% of these mismatch cancellations were associated with synchronisation delays exceeding 60 minutes.

These findings support further investigation into inventory synchronisation, stock reservation and fulfilment validation.

The analysis provides an evidence-based foundation for the proposed improvements documented in the Business Analysis section.

---

**Disclaimer:** This case study uses synthetic data created exclusively for portfolio and educational purposes. All findings are illustrative and do not represent the actual performance of any retailer.
