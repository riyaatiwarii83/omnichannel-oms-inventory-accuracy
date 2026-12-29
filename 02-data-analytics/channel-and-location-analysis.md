# Channel and Location Analysis – Omnichannel OMS Inventory Accuracy

## 1. Document Overview

| Attribute | Details |
|---|---|
| Project | Northstar Retail – Omnichannel OMS Inventory Accuracy |
| Document | Channel and Location Analysis |
| Dataset | Synthetic Omnichannel Retail Orders |
| Analysis Period | 1 September – 29 November 2026 |
| Total Orders | 12,000 |
| Status | Completed – Baseline Analysis |
| Version | 1.0 |

## 2. Objective

The objective of this analysis is to examine order cancellations and inventory mismatch cancellations across different sales channels and fulfilment locations.

The analysis aims to identify variations in operational performance and highlight areas that may require further investigation.

## 3. Sales Channel Analysis

### 3.1 Order and Cancellation Distribution

| Sales Channel | Total Orders | Cancelled Orders | Cancellation Rate | Inventory Mismatch Cancellations |
|---|---:|---:|---:|---:|
| Website | 5,361 | 423 | 7.89% | 137 |
| Mobile App | 4,845 | 385 | 7.95% | 142 |
| Physical Store | 1,794 | 152 | 8.47% | 57 |
| **Total** | **12,000** | **960** | **8.00%** | **336** |

### 3.2 Key Observations

1. The Website accounts for the highest order volume, with 5,361 orders.
2. The Mobile App records the highest number of inventory mismatch cancellations, with 142.
3. The Physical Store has the highest overall cancellation rate at 8.47%.
4. The Website has the lowest overall cancellation rate at 7.89%.
5. The cancellation rates across all three channels are relatively close.

### 3.3 Interpretation

The Mobile App contributes the highest absolute number of inventory mismatch cancellations.

However, this should be interpreted alongside its total order volume. A higher cancellation count does not automatically indicate poorer inventory accuracy.

The Physical Store has the highest overall cancellation rate, but this includes cancellations caused by reasons other than inventory mismatch.

Further investigation is required to understand whether differences in order processing, inventory updates or fulfilment practices contribute to these patterns.

## 4. Fulfilment Location Analysis

### 4.1 Order and Cancellation Distribution

| Fulfilment Location | Total Orders | Cancelled Orders | Cancellation Rate | Inventory Mismatch Cancellations |
|---|---:|---:|---:|---:|
| Indore DC | 3,311 | 269 | 8.12% | 94 |
| Mumbai DC | 3,018 | 243 | 8.05% | 94 |
| Bengaluru DC | 2,606 | 188 | 7.21% | 64 |
| Delhi Store | 1,670 | 130 | 7.78% | 39 |
| Pune Store | 1,395 | 130 | 9.32% | 45 |
| **Total** | **12,000** | **960** | **8.00%** | **336** |

### 4.2 Key Observations

1. Indore DC processes the highest order volume, with 3,311 orders.
2. Indore DC and Mumbai DC record the highest number of inventory mismatch cancellations, with 94 each.
3. Pune Store has the highest overall cancellation rate at 9.32%.
4. Bengaluru DC has the lowest overall cancellation rate at 7.21%.
5. The difference between overall cancellation rates across locations suggests that operational patterns may vary by fulfilment location.

### 4.3 Interpretation

Indore DC and Mumbai DC contribute the highest absolute number of inventory mismatch cancellations.

Pune Store has the highest overall cancellation rate, but its inventory mismatch cancellation count is lower than that of Indore DC and Mumbai DC.

These observations highlight the importance of examining cancellation counts and cancellation rates separately.

The available data does not establish whether location-specific inventory practices, stock allocation or synchronisation processes explain the differences.

## 5. Channel and Location Cross-Analysis

The following table examines the distribution of inventory mismatch cancellations across sales channels and fulfilment locations.

| Fulfilment Location | Mobile App | Physical Store | Website | Total |
|---|---:|---:|---:|---:|
| Bengaluru DC | 29 | 9 | 26 | 64 |
| Delhi Store | 14 | 9 | 16 | 39 |
| Indore DC | 34 | 16 | 44 | 94 |
| Mumbai DC | 45 | 12 | 37 | 94 |
| Pune Store | 20 | 11 | 14 | 45 |
| **Total** | **142** | **57** | **137** | **336** |

### 5.1 Key Observations

- Mumbai DC and Mobile App account for 45 inventory mismatch cancellations.
- Indore DC and Website account for 44 inventory mismatch cancellations.
- These two combinations contribute 89 of the 336 mismatch cancellations, approximately 26.5%.
- Indore DC and Mumbai DC have the same total number of inventory mismatch cancellations.

### 5.2 Interpretation

The cross-analysis identifies combinations of sales channels and fulfilment locations with relatively high absolute mismatch cancellation counts.

However, the table does not include total orders for each channel-location combination.

Therefore, these figures should be treated as cancellation counts rather than risk or cancellation rates.

Further analysis using the total order volume for each combination would be required to establish comparable rates.

## 6. Consolidated Business Insights

| Area | Observation | Potential Investigation |
|---|---|---|
| Sales Channel | Mobile App has the highest mismatch cancellation count | Review channel-specific inventory availability and reservation flows |
| Sales Channel | Physical Store has the highest overall cancellation rate | Examine cancellation reasons and store fulfilment processes |
| Fulfilment Location | Indore DC and Mumbai DC have the highest mismatch counts | Review stock allocation and inventory movement processes |
| Fulfilment Location | Pune Store has the highest overall cancellation rate | Investigate cancellation reasons beyond inventory mismatch |
| Channel and Location | Mumbai DC–Mobile App and Indore DC–Website have high absolute mismatch counts | Compare order volumes and investigate operational differences |

## 7. Recommendations for Further Investigation

Based on the observed patterns, the following investigations are proposed:

1. Review inventory synchronisation processes across all sales channels.
2. Examine stock reservation and allocation practices at Indore DC and Mumbai DC.
3. Investigate cancellation reasons at Pune Store.
4. Compare channel-location cancellation rates using their respective order volumes.
5. Review inventory discrepancy records to understand how stock availability changes between checkout and fulfilment.
6. Validate the findings with inventory, fulfilment and technical stakeholders.

These are proposed investigation areas and not confirmed root causes.

## 8. Limitations

- The dataset is synthetic.
- Channel and location comparisons are based on the constructed dataset.
- Absolute cancellation counts do not independently establish operational risk.
- Channel-location rates cannot be calculated reliably without the corresponding total order volumes in each combination.
- The analysis does not establish causation between sales channels, fulfilment locations and inventory mismatch cancellations.

## 9. Conclusion

The channel and location analysis identifies differences in cancellation patterns across the Northstar Retail operating environment.

The Mobile App records the highest inventory mismatch cancellation count, while the Physical Store records the highest overall cancellation rate.

At the fulfilment location level, Indore DC and Mumbai DC record the highest inventory mismatch cancellation counts, while Pune Store has the highest overall cancellation rate.

These findings provide direction for further investigation into inventory synchronisation, stock reservation and fulfilment processes.

## 10. Disclaimer

This analysis uses entirely synthetic data created for portfolio and educational purposes. All business scenarios and findings are illustrative and do not represent actual retailer performance.
