
# Functional Requirements Document (FRD)
## Omnichannel Inventory Accuracy and Order Cancellation Reduction

| Document Detail | Description |
|---|---|
| Organisation | Northstar Retail (Fictional) |
| Project | Omnichannel OMS Inventory Accuracy |
| Document Type | Functional Requirements Document |
| Version | 1.0 |
| Status | Draft — Proposed System Requirements |

---

## 1. Introduction

### 1.1 Purpose

This document defines the functional behaviour expected from the proposed Order Management System (OMS) improvements.

It translates the business requirements into system-level functions covering inventory validation, stock reservation, synchronisation, fulfilment allocation and exception handling.

### 1.2 Background

Analysis of the synthetic dataset identified 336 inventory mismatch cancellations during the 90-day analysis period.

The proposed solution aims to reduce these cancellations by improving inventory availability validation and reservation controls throughout the order lifecycle.

## 2. System Scope

The proposed functional improvements cover:

- Inventory availability checks.
- Available-to-promise inventory validation.
- Inventory reservation.
- Reservation failure handling.
- Inventory synchronisation.
- Alternative fulfilment location selection.
- Fulfilment-stage validation.
- Exception logging and monitoring.

## 3. Functional Requirements

### FR-01: Inventory Availability Check

**Related BR:** BR-01

The OMS shall retrieve the latest available inventory information for the requested product and fulfilment location when an order is submitted.

**Expected Behaviour:**
- The OMS identifies the requested product and quantity.
- The OMS retrieves the relevant available-to-promise inventory.
- The OMS compares available inventory with requested quantity.
- The OMS proceeds to reservation only when sufficient inventory is available.

**Priority:** High

### FR-02: Inventory Reservation

**Related BR:** BR-02

The OMS shall reserve the required inventory against an order before confirming successful stock allocation.

**Expected Behaviour:**
- The OMS initiates a reservation request.
- The reservation operation validates current available inventory.
- The system prevents concurrent transactions from reserving the same available units.
- A successful reservation is associated with the relevant order.
- Reservation status is recorded.

**Priority:** High

### FR-03: Reservation Failure Handling

**Related BR:** BR-03

The OMS shall handle unsuccessful inventory reservation attempts according to configured business rules.

**Expected Behaviour:**
- The OMS identifies unsuccessful reservation attempts.
- The reservation failure is recorded.
- The system applies agreed retry rules where applicable.
- The system may check alternative fulfilment locations.
- The order must not be confirmed as successfully reserved when reservation fails.
- If no valid fulfilment option is available, the customer is informed that the requested order cannot be fulfilled.

**Priority:** High

### FR-04: Inventory Synchronisation

**Related BR:** BR-04

The system shall support timely inventory updates across connected sales channels.

**Expected Behaviour:**
- Inventory updates are communicated to connected sales channels.
- Inventory changes are reflected in channel availability information.
- Failed or delayed updates are identifiable.
- Synchronisation status is available for monitoring.

**Priority:** High

### FR-05: Alternative Fulfilment Location Selection

**Related BR:** BR-05

The OMS shall support checking alternative fulfilment locations when the preferred location cannot fulfil the requested quantity.

**Expected Behaviour:**
- The OMS identifies alternative eligible fulfilment locations.
- Available inventory is checked at each eligible location.
- Allocation follows configured business priorities and fulfilment rules.
- The selected location is associated with the order.
- If no eligible location has sufficient inventory, the order follows the defined exception process.

**Priority:** Medium

### FR-06: Fulfilment Inventory Validation

**Related BR:** BR-06

The OMS shall support validation of allocated inventory before fulfilment proceeds.

**Expected Behaviour:**
- The allocated stock is checked before fulfilment.
- Any discrepancy between expected and available inventory is identified.
- Affected orders are flagged for exception handling.
- The discrepancy is recorded for investigation.

**Priority:** High

### FR-07: Inventory Exception Recording

**Related BR:** BR-07

The OMS shall record inventory-related order exceptions.

**Expected Behaviour:**
- Each exception is associated with its order.
- The exception type and relevant details are recorded.
- Exception status can be tracked.
- Relevant operational users can access exception information based on their permissions.

**Priority:** High

### FR-08: Synchronisation Monitoring

**Related BR:** BR-08

The system shall provide visibility into delayed and failed inventory synchronisation events.

**Expected Behaviour:**
- Synchronisation events are logged.
- Failed updates are identifiable.
- Delay thresholds can be configured according to agreed business rules.
- Alerts or escalations are triggered when configured thresholds are exceeded.
- Synchronisation issues can be reviewed by authorised users.

**Priority:** Medium

## 4. Functional Process Flow

```mermaid
flowchart TD
    A([Order Submitted]) --> B[Retrieve Available Inventory]
    B --> C{Sufficient Stock?}
    C -->|No| D[Check Alternative Location]
    D --> E{Alternative Available?}
    E -->|No| F[Reject / Exception]
    E -->|Yes| G[Attempt Reservation]
    C -->|Yes| G
    G --> H{Reservation Successful?}
    H -->|No| I[Apply Retry / Alternative Rules]
    I --> J{Reservation Successful?}
    J -->|No| F
    J -->|Yes| K[Confirm Order]
    H -->|Yes| K
    K --> L[Allocate for Fulfilment]
    L --> M[Validate Allocated Stock]
    M --> N{Stock Available?}
    N -->|Yes| O[Pick, Pack and Dispatch]
    N -->|No| P[Record Inventory Exception]
    P --> Q[Investigate / Reallocate / Cancel]
```

## 5. Data Requirements

| Data Element | Description | Purpose |
|---|---|---|
| Order ID | Unique order identifier | Link inventory operations to orders |
| Product ID | Unique product identifier | Identify requested inventory |
| Fulfilment Location ID | Location assigned to the order | Identify stock source |
| Requested Quantity | Quantity requested by customer | Validate stock requirements |
| Available Quantity | Quantity available for allocation | Determine stock sufficiency |
| Reserved Quantity | Quantity reserved against an order | Track inventory allocation |
| Reservation Status | Current reservation outcome | Identify successful or failed reservations |
| Sync Timestamp | Time of inventory synchronisation | Monitor update freshness |
| Exception Type | Inventory-related exception category | Support investigation |
| Exception Status | Current exception status | Track resolution |

## 6. Business Rules and System Behaviour

| Rule ID | Description |
|---|---|
| RULE-01 | Inventory must be validated before successful order confirmation. |
| RULE-02 | Inventory reservation must prevent conflicting stock allocations. |
| RULE-03 | Failed reservations must not be treated as successful reservations. |
| RULE-04 | Retry attempts must follow agreed limits and business rules. |
| RULE-05 | Alternative location allocation must follow eligibility and priority rules. |
| RULE-06 | Inventory discrepancies must be recorded and traceable. |
| RULE-07 | Synchronisation delays and failures must be monitored against agreed thresholds. |

## 7. Error and Exception Scenarios

| Scenario | Expected System Behaviour |
|---|---|
| Insufficient inventory | Prevent successful reservation and evaluate alternatives |
| Reservation failure | Record failure and apply configured retry rules |
| Inventory sync failure | Log failure and trigger configured monitoring |
| Alternative location unavailable | Follow order rejection or customer alternative process |
| Fulfilment stock discrepancy | Raise an inventory exception |
| Missing inventory information | Prevent unsafe confirmation and follow defined error handling |

## 8. Non-Functional Considerations

The following areas require technical validation:

- Response time for inventory validation and reservation.
- Reliability during concurrent order transactions.
- Availability of inventory services.
- Security and role-based access to exception information.
- Auditability of reservation and inventory changes.
- Scalability during high-volume sales periods.

Specific technical thresholds will be agreed with the technical team.

## 9. Requirement Traceability

| Business Requirement | Functional Requirement |
|---|---|
| BR-01 | FR-01 |
| BR-02 | FR-02 |
| BR-03 | FR-03 |
| BR-04 | FR-04 |
| BR-05 | FR-05 |
| BR-06 | FR-06 |
| BR-07 | FR-07 |
| BR-08 | FR-08 |

## 10. Assumptions and Dependencies

- The OMS supports or can be extended to support the proposed inventory functions.
- Inventory data is available from relevant systems.
- Reservation and retry rules will be approved by business stakeholders.
- Alternative fulfilment location rules will be defined.
- Technical teams will validate the feasibility of the proposed functionality.
- Monitoring thresholds will be agreed before implementation.

## 11. Open Questions

| ID | Question | Responsible Stakeholder |
|---|---|---|
| OQ-01 | When exactly should inventory reservation occur? | Product Owner |
| OQ-02 | What retry limit should apply to failed reservations? | Product Owner / Technical Team |
| OQ-03 | How should alternative fulfilment locations be prioritised? | Inventory Manager |
| OQ-04 | What synchronisation delay should trigger an alert? | Technical Team |
| OQ-05 | What should happen when fulfilment validation fails? | Fulfilment Manager |

## 12. Conclusion

This FRD defines the proposed functional behaviour required to improve inventory validation, reservation, synchronisation and exception handling.

The requirements will serve as the foundation for user stories, acceptance criteria and user acceptance testing.

---

## 13. Disclaimer

Northstar Retail is a fictional organisation. All functional requirements and scenarios are proposed for portfolio demonstration purposes.

They have not been approved, implemented or validated in an actual production OMS environment.
