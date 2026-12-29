
# Stakeholder Interview Guide
## Omnichannel Inventory Accuracy and Order Cancellation Reduction

| Document Detail | Description |
|---|---|
| Organisation | Northstar Retail (Fictional) |
| Project | Omnichannel OMS Inventory Accuracy |
| Document Type | Stakeholder Interview Guide |
| Version | 1.0 |
| Status | Prepared for Stakeholder Discovery |

---

## 1. Interview Objective

The objective of these interviews is to understand the existing order placement, inventory validation, reservation and fulfilment processes.

The interviews aim to identify business rules, operational challenges, system dependencies and potential gaps contributing to inventory mismatch cancellations.

The findings will support AS-IS process documentation, root cause investigation and future-state requirements.

## 2. Stakeholders to Interview

| Stakeholder | Area of Responsibility | Information Required |
|---|---|---|
| Product Owner | OMS business functionality | Order lifecycle, inventory rules and system behaviour |
| Inventory Manager | Inventory operations | Stock updates, inventory accuracy and reservation practices |
| Fulfilment Manager | Order fulfilment | Picking, stock verification and exception handling |
| Customer Service Manager | Customer experience | Cancellation patterns and customer complaints |
| Technical / Integration Team | System integrations | Inventory synchronisation, update frequency and failures |

## 3. Interview Questions

### 3.1 Order Placement and Inventory Reservation

1. At what stage does the OMS reserve inventory: order placement, payment confirmation or another stage?
2. Does the OMS validate available stock again before confirming an order?
3. What happens when inventory becomes unavailable between the initial stock check and the reservation attempt?
4. Can multiple orders reserve or attempt to purchase the same available inventory simultaneously?

### 3.2 Inventory Synchronisation

5. How frequently is inventory synchronised across the website, mobile application and physical stores?
6. Which system acts as the primary source of inventory availability?
7. Are inventory updates processed in real time, at scheduled intervals or through event-based integrations?
8. How are failed or delayed inventory synchronisation events identified and resolved?

### 3.3 Fulfilment and Exception Handling

9. At what stage does the fulfilment team discover insufficient inventory?
10. What happens when the physical stock available is lower than the quantity requested in an order?
11. Are orders automatically cancelled, partially fulfilled, reassigned to another location or escalated for manual intervention?
12. Is there a defined process for investigating recurring inventory mismatch cancellations?

### 3.4 Business Impact

13. Which teams are most affected by inventory mismatch cancellations?
14. How are customer complaints and cancellation-related operational costs monitored?
15. Which business KPIs are currently used to measure inventory accuracy and fulfilment performance?

## 4. Evidence to Request

| Evidence | Purpose |
|---|---|
| Current order lifecycle documentation | Understand the existing process |
| Inventory reservation business rules | Identify reservation triggers and conditions |
| Inventory synchronisation configuration | Understand update frequency and dependencies |
| OMS order status history | Trace how orders move through the system |
| Inventory adjustment logs | Investigate stock changes |
| Failed integration / sync logs | Identify synchronisation exceptions |
| Cancellation reports | Validate cancellation patterns |

## 5. Expected Interview Outputs

- Confirmed AS-IS order lifecycle.
- Documented inventory reservation rules.
- Identified system and operational dependencies.
- Inventory synchronisation exception scenarios.
- Stakeholder pain points.
- List of confirmed issues and outstanding questions.
- Inputs for root cause analysis and future-state requirements.

## 6. Assumptions and Limitations

Northstar Retail is a fictional organisation. No actual stakeholder interviews have been conducted.

The questions and evidence requests are proposed for a simulated business analysis exercise. Responses and findings will not be presented as actual stakeholder feedback.

Any unverified process details will be explicitly labelled as assumptions until validated.

## 7. Next Steps

1. Review the interview guide with relevant stakeholders in a real project.
2. Capture responses and supporting evidence.
3. Validate the existing order and inventory processes.
4. Develop the AS-IS process map.
5. Investigate confirmed process gaps and root causes.

---

**Disclaimer:** Northstar Retail is a fictional organisation. This interview guide is created for portfolio demonstration purposes and does not represent actual stakeholder interviews or internal processes of any real organisation.
