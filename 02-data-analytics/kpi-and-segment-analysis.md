# KPI and Segment Analysis – Omnichannel OMS Inventory Accuracy

## 1. Analysis Overview

This document examines overall order performance and compares cancellation patterns across sales channels and fulfilment locations.

**Dataset:** 12,000 synthetic orders  
**Analysis Period:** 1 September – 29 November 2026

## 2. Overall KPI Analysis

| KPI | Value |
|---|---:|
| Total Orders | 12,000 |
| Fulfilled Orders | 11,040 |
| Cancelled Orders | 960 |
| Overall Cancellation Rate | 8.00% |
| Inventory Mismatch Cancellations | 336 |
| Mismatch Share of Cancellations | 35.00% |
| Inventory Mismatch Cancellation Rate | 2.80% |

### Key Calculations

**Overall Cancellation Rate**

(960 / 12,000) × 100 = 8%

**Inventory Mismatch Share of Cancellations**

(336 / 960) × 100 = 35%

**Inventory Mismatch Cancellation Rate**

(336 / 12,000) × 100 = 2.8%

## 3. Sales Channel Analysis

| Sales Channel | Total Orders | Cancelled Orders | Cancellation Rate | Inventory Mismatch Cancellations |
|---|---:|---:|---:|---:|
| Website | 5,361 | 423 | 7.89% | 137 |
| Mobile App | 4,845 | 385 | 7.95% | 142 |
| Physical Store | 1,794 | 152 | 8.47% | 57 |
| **Total** | **12,000** | **960** | **8.00%** | **336** |

### Observations

- Website accounts for the highest order volume, with 5,361 orders.
- Mobile App records the highest inventory mismatch cancellation count, with 142.
- Physical Store has the highest overall cancellation rate at 8.47%.
- Website has the lowest overall cancellation rate at 7.89%.

The Mobile App's higher mismatch cancellation count should be interpreted alongside its order volume. Absolute counts alone do not establish that a channel has poorer inventory accuracy.

## 4. Fulfilment Location Analysis

| Fulfilment Location | Total Orders | Cancelled Orders | Cancellation Rate | Inventory Mismatch Cancellations |
|---|---:|---:|---:|---:|
| Indore DC | 3,311 | 269 | 8.12% | 94 |
| Mumbai DC | 3,018 | 243 | 8.05% | 94 |
| Bengaluru DC | 2,606 | 188 | 7.21% | 64 |
| Delhi Store | 1,670 | 130 | 7.78% | 39 |
| Pune Store | 1,395 | 130 | 9.32% | 45 |
| **Total** | **12,000** | **960** | **8.00%** | **336** |

### Observations

- Indore DC and Mumbai DC record the highest inventory mismatch cancellation counts, with 94 each.
- Pune Store has the highest overall cancellation rate at 9.32%.
- Bengaluru DC has the lowest overall cancellation rate at 7.21%.
- Indore DC handles the highest order volume.

These differences indicate areas worth investigating, but do not independently establish location-specific process failures.

## 5. Business Impact Estimation

For this case study, the average order value is assumed to be ₹2,500.

Estimated gross order value associated with inventory mismatch cancellations:

336 × ₹2,500 = ₹8,40,000

**Estimated associated gross order value: ₹8.4 lakh**

This is an illustrative estimate, not confirmed lost revenue or profit. Actual recovery, replacement orders and profit margins are not available.

## 6. Proposed Improvement Target

The project proposes a 50% reduction in inventory mismatch cancellations over a comparable 90-day period.

| Metric | Baseline | Proposed Target |
|---|---:|---:|
| Inventory Mismatch Cancellations | 336 | 168 |
| Proposed Reduction | — | 50% |

This is a proposed business target, not an achieved result.

## 7. Consolidated Business Insights

| Observation | Potential Investigation |
|---|---|
| Inventory mismatch accounts for 35% of cancellations | Review inventory validation and reservation processes |
| Mobile App has the highest mismatch cancellation count | Examine channel-specific inventory availability flows |
| Physical Store has the highest overall cancellation rate | Investigate cancellation reasons and store fulfilment processes |
| Indore DC and Mumbai DC have the highest mismatch counts | Review stock allocation and inventory movement processes |
| Pune Store has the highest overall cancellation rate | Examine cancellation reasons beyond inventory mismatch |

## 8. Recommendations

Based on the observed patterns, the following actions are proposed:

1. Review inventory synchronisation across sales channels.
2. Investigate stock reservation and allocation practices.
3. Examine cancellation patterns at Pune Store.
4. Compare channel-location cancellation rates using their respective order volumes.
5. Monitor inventory mismatch cancellations as a key operational KPI.

These recommendations require further validation through stakeholder discussions and system-level evidence.

## 9. Limitations

- All findings are derived from synthetic data.
- The average order value is an illustrative assumption.
- Absolute cancellation counts do not independently establish operational risk.
- The analysis identifies patterns and associations, not proven root causes.
- Proposed improvement targets have not been implemented or validated.

## 10. Conclusion

The analysis identifies inventory mismatch as a significant contributor to order cancellations, accounting for 35% of all cancellations.

Differences across sales channels and fulfilment locations provide useful directions for further investigation into inventory synchronisation, stock reservation and fulfilment processes.

The findings establish a baseline for evaluating proposed improvements to inventory accuracy and order fulfilment.

---

**Disclaimer:** This case study uses entirely synthetic data created for portfolio and educational purposes. It does not represent the actual performance of any retailer.
