
# Business Analysis Report
## Improving Inventory Accuracy and Reducing Order Cancellations in an Omnichannel Retail Business

| Document Detail | Description |
|---|---|
| Organisation | Northstar Retail (Fictional) |
| Project | Omnichannel OMS Inventory Accuracy |
| Analysis Period | 90 Days |
| Dataset | 12,000 Synthetic Order Records |
| Document Type | Business Analysis Report |
| Version | 1.0 |
| Status | Initial Analysis |

---

## 1. Executive Summary

Northstar Retail operates across multiple sales channels, including its website, mobile application and physical stores.

The business is experiencing order cancellations, with inventory mismatch identified as a significant cancellation category. These cancellations occur when an order is accepted despite insufficient stock being available at the fulfilment stage.

Analysis of the 90-day synthetic dataset identified 960 cancelled orders, representing an overall cancellation rate of 8%.

Of these cancellations, 336 (35%) were categorised as inventory mismatch cancellations.

All 336 inventory mismatch cancellations were associated with inventory synchronisation delays exceeding 30 minutes. Additionally, all 336 records showed insufficient stock at fulfilment compared with the order quantity.

These findings indicate a potential gap between inventory availability presented at checkout and stock available when an order reaches fulfilment.

The project will investigate inventory synchronisation, stock reservation and order validation processes to identify opportunities to improve inventory accuracy and reduce avoidable cancellations.

## 2. Business Problem

Customers may place orders based on inventory availability displayed by a sales channel. However, by the time the order reaches fulfilment, the available stock may be insufficient to fulfil the requested quantity.

This can result in:

- Order cancellations after customer orders have been accepted.
- Poor customer experience and reduced confidence in inventory availability.
- Additional operational effort to investigate and resolve cancelled orders.
- Potential loss of sales opportunities.

The underlying process or system issue has not yet been established. Further investigation is required to determine whether inventory synchronisation, stock reservation, concurrent orders or other operational factors contribute to the discrepancy.

## 3. Quantitative Findings

The following findings were identified from the synthetic dataset:

| Metric | Result |
|---|---:|
| Total Orders | 12,000 |
| Cancelled Orders | 960 |
| Overall Cancellation Rate | 8% |
| Inventory Mismatch Cancellations | 336 |
| Mismatch Share of Cancellations | 35% |
| Total Calculated Stock Shortfall | 425 units |
| Average Shortfall per Mismatch Cancellation | 1.26 units |
| Maximum Shortfall in a Mismatch Cancellation | 3 units |

## 4. Key Analytical Observations

### 4.1 Inventory Mismatch Is a Significant Cancellation Category

Inventory mismatch accounts for 35% of all cancelled orders, making it a meaningful area for business investigation.

### 4.2 Inventory Synchronisation Delay Is Associated with Mismatch Cancellations

All 336 mismatch cancellations occurred in records with synchronisation delays exceeding 30 minutes.

Of these, 280 (83.33%) had synchronisation delays exceeding 60 minutes.

This is a strong association within the dataset, but does not independently establish that synchronisation delay caused the cancellations.

### 4.3 Fulfilment Stock Was Insufficient

All 336 mismatch cancellation records showed insufficient inventory at fulfilment compared with the requested order quantity.

The calculated stock shortfall across these records was 425 units.

### 4.4 The Issue Appears Across Sales Channels and Fulfilment Locations

Inventory mismatch cancellations were recorded across the website, mobile application and physical store channels, as well as all five fulfilment locations.

This suggests that the investigation should consider shared OMS processes and controls rather than assume the problem is isolated to one channel or location.

## 5. Business Impact

The observed issue may affect the business in several ways:

- Customer dissatisfaction due to cancelled orders.
- Additional workload for customer service and fulfilment teams.
- Reduced confidence in inventory availability information.
- Potential revenue opportunity loss.

For initial impact sizing, an assumed average order value of ₹2,500 gives an associated gross order value of ₹8.4 lakh across the 336 mismatch cancellation records.

This is an estimate of order value associated with the cancellations, not confirmed lost revenue or profit.

## 6. Working Hypotheses for Further Investigation

The following are possible explanations, not confirmed root causes:

1. Inventory updates may not be reaching all sales channels promptly.
2. Stock may not be reserved consistently when orders are placed.
3. Multiple orders may be competing for the same available inventory.
4. Inventory validation may not occur at the appropriate point in the order lifecycle.
5. Inventory adjustments or other stock movements may not be reflected consistently.

These hypotheses require further investigation and validation.

## 7. Proposed Business Objective

Investigate and improve the inventory availability and order validation process to reduce inventory mismatch cancellations.

**Proposed target:** Reduce inventory mismatch cancellations by 50%, from 336 to 168 per comparable 90-day period.

This is a proposed target, not an achieved result.

## 8. Scope of Further Investigation

The next phase will examine:

- Current inventory synchronisation processes.
- Inventory reservation and allocation rules.
- Order placement and fulfilment validation.
- Inventory updates across sales channels.
- Exception handling when sufficient stock is unavailable.
- Roles and responsibilities across business and technical teams.

## 9. Conclusion

The analysis identifies inventory mismatch as a substantial contributor to order cancellations in the Northstar Retail synthetic dataset.

The association between longer synchronisation delays and inventory mismatch cancellations, combined with insufficient fulfilment stock, provides a clear direction for further investigation.

The next phase will document the existing order and inventory processes, validate potential root causes, and define business and system requirements for an improved future-state process.

## 10. Disclaimer

Northstar Retail is a fictional organisation. All datasets, metrics, findings and business scenarios in this report are synthetic and created for portfolio demonstration purposes.

They do not represent actual HotWax, Barclays or any other organisation's internal data or performance.
