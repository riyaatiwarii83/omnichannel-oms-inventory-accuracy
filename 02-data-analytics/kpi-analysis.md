# KPI Analysis – Omnichannel OMS Inventory Accuracy

## 1. Document Overview

| Attribute | Details |
|---|---|
| Project | Northstar Retail – Omnichannel OMS Inventory Accuracy |
| Document | KPI Analysis |
| Dataset | Synthetic Omnichannel Retail Orders |
| Analysis Period | 1 September – 29 November 2026 |
| Total Records | 12,000 |
| Status | Completed – Baseline Analysis |
| Version | 1.0 |

## 2. Objective

The objective of this analysis is to establish baseline performance metrics for order cancellations and inventory mismatch cancellations.

These KPIs will help quantify the scale of the inventory-related fulfilment problem and provide a reference point against which proposed improvements can be evaluated.

## 3. KPI Definitions

| KPI | Definition |
|---|---|
| Total Orders | Total number of orders in the dataset |
| Cancelled Orders | Number of orders with Cancelled status |
| Cancellation Rate | Cancelled Orders / Total Orders × 100 |
| Inventory Mismatch Cancellations | Cancelled orders with Inventory mismatch as the cancellation reason |
| Mismatch Share of Cancellations | Inventory Mismatch Cancellations / Cancelled Orders × 100 |

## 4. Overall KPI Results

| KPI | Value |
|---|---:|
| Total Orders | 12,000 |
| Fulfilled Orders | 11,040 |
| Cancelled Orders | 960 |
| Overall Cancellation Rate | 8.00% |
| Inventory Mismatch Cancellations | 336 |
| Mismatch Share of Cancellations | 35.00% |

## 5. KPI Calculations

### 5.1 Overall Cancellation Rate

Formula:

Cancellation Rate = (Cancelled Orders / Total Orders) × 100

Calculation:

(960 / 12,000) × 100 = 8%

### 5.2 Inventory Mismatch Share

Formula:

Mismatch Share = (Inventory Mismatch Cancellations / Cancelled Orders) × 100

Calculation:

(336 / 960) × 100 = 35%

### 5.3 Inventory Mismatch Cancellation Rate

Formula:

Inventory Mismatch Cancellation Rate = (Inventory Mismatch Cancellations / Total Orders) × 100

Calculation:

(336 / 12,000) × 100 = 2.8%

## 6. Business Interpretation

The baseline analysis highlights three important observations:

1. The overall cancellation rate is 8%, meaning 960 of the 12,000 orders were cancelled during the analysis period.

2. Inventory mismatch accounts for 35% of all cancellations, making it the largest individual cancellation category in the dataset.

3. Inventory mismatch cancellations represent 2.8% of all orders.

These findings indicate that inventory-related cancellations are a significant area for further operational investigation.

## 7. Business Impact Estimation

For the purpose of this case study, the average order value is assumed to be ₹2,500.

Estimated gross order value associated with inventory mismatch cancellations:

336 × ₹2,500 = ₹8,40,000

**Estimated associated gross order value: ₹8.4 lakh**

This figure represents the assumed order value associated with the affected cancellations. It should not be interpreted as confirmed lost revenue or profit, as actual recovery, replacement orders, margins and customer retention are not available in the dataset.

## 8. Proposed Improvement Target

The project proposes reducing inventory mismatch cancellations by 50% over a comparable 90-day period.

| Metric | Baseline | Proposed Target |
|---|---:|---:|
| Inventory Mismatch Cancellations | 336 | 168 |
| Reduction | — | 50% |

The proposed target is intended to provide a measurable improvement objective.

It is not an achieved result or a validated forecast.

## 9. KPI Monitoring Recommendations

The following KPIs should be monitored during any future implementation:

- Overall order cancellation rate.
- Inventory mismatch cancellation count.
- Inventory mismatch cancellation rate.
- Inventory mismatch share of total cancellations.
- Inventory synchronisation delay.
- Stock reservation failure rate.
- Fulfilment stock discrepancy rate.
- Inventory exception resolution time.

Monitoring these metrics together would provide a more complete view of inventory accuracy and order fulfilment performance.

## 10. Limitations

- All results are derived from synthetic data.
- The assumed average order value is illustrative.
- The analysis establishes baseline metrics, not post-implementation improvements.
- The relationship between inventory synchronisation delays and cancellations requires further investigation.
- Proposed targets require business stakeholder agreement.

## 11. Conclusion

The KPI analysis establishes an initial performance baseline for the Northstar Retail case study.

Out of 12,000 orders, 960 were cancelled, with 336 cancellations attributed to inventory mismatch.

Inventory mismatch therefore represents 35% of all cancellations and is a priority area for further investigation.

The proposed 50% reduction target provides a measurable objective for the future-state process improvements documented in the Business Analysis section.

## 12. Disclaimer

This analysis is based entirely on synthetic data created for portfolio and educational purposes. All results, assumptions and proposed targets are illustrative and do not represent the performance of an actual retailer.
