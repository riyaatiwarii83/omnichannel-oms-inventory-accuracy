
# User Stories and Acceptance Criteria
## Omnichannel Inventory Accuracy and Order Cancellation Reduction

| Document Detail | Description |
|---|---|
| Organisation | Northstar Retail (Fictional) |
| Project | Omnichannel OMS Inventory Accuracy |
| Document Type | User Stories and Acceptance Criteria |
| Version | 1.0 |
| Status | Draft — Proposed User Stories |

---

## 1. Introduction

### 1.1 Purpose

This document translates the proposed business and functional requirements into user stories and acceptance criteria.

The user stories describe the expected system behaviour from the perspective of customers and internal business users.

Acceptance criteria define the conditions that must be met for each story to be considered complete.

## 2. User Stories

### US-01: Inventory Availability Check

**Related Requirement:** FR-01

**User Story:**

As a customer, I want to see accurate product availability before placing an order so that I do not order products that cannot be fulfilled.

**Acceptance Criteria:**

- Given a customer selects a product, when the sales channel retrieves inventory information, then the latest available inventory information should be displayed.
- Given sufficient inventory is available, when the customer submits an order, then the order should proceed to inventory reservation.
- Given insufficient inventory is available, when the customer attempts to place an order, then the system should follow the defined unavailable-stock process.

**Priority:** High

---

### US-02: Inventory Reservation

**Related Requirement:** FR-02

**User Story:**

As an inventory manager, I want stock to be reserved successfully against confirmed orders so that the same available inventory is not allocated to multiple orders.

**Acceptance Criteria:**

- Given sufficient available inventory exists, when an order requests a reservation, then the OMS should reserve the requested quantity.
- Given two orders attempt to reserve the same limited stock concurrently, when both reservation requests are processed, then the system must prevent total successful reservations from exceeding available inventory.
- Given a reservation is successful, when the order is updated, then the reservation status should be recorded against the order.

**Priority:** High

---

### US-03: Reservation Failure Handling

**Related Requirement:** FR-03

**User Story:**

As an order management user, I want failed inventory reservations to be handled through defined business rules so that orders are not incorrectly confirmed.

**Acceptance Criteria:**

- Given a reservation attempt fails, when the OMS receives the failure response, then the failure should be recorded.
- Given retry rules permit another attempt, when the configured retry process is triggered, then the OMS should attempt reservation again.
- Given all permitted reservation attempts fail, when no eligible alternative location is available, then the order should not be confirmed as successfully reserved.
- Given the order cannot be fulfilled, when the exception process is completed, then the customer should receive the appropriate notification.

**Priority:** High

---

### US-04: Inventory Synchronisation

**Related Requirement:** FR-04

**User Story:**

As an inventory manager, I want inventory updates to be communicated to all connected sales channels in a timely manner so that customers receive consistent availability information.

**Acceptance Criteria:**

- Given an inventory quantity changes, when the update is processed, then the updated inventory information should be communicated to connected channels.
- Given an inventory update fails, when the failure is detected, then the event should be logged.
- Given inventory information is delayed beyond an agreed threshold, when the monitoring rule is triggered, then an alert should be generated.

**Priority:** High

---

### US-05: Alternative Fulfilment Location

**Related Requirement:** FR-05

**User Story:**

As a fulfilment manager, I want the OMS to check eligible alternative fulfilment locations when the preferred location lacks sufficient stock so that more orders can be fulfilled.

**Acceptance Criteria:**

- Given the preferred fulfilment location has insufficient inventory, when an order is evaluated, then the OMS should check eligible alternative locations.
- Given an alternative location has sufficient available inventory, when the allocation rules are applied, then the OMS should select an eligible location.
- Given no eligible alternative location has sufficient inventory, when the allocation process ends, then the order should follow the defined exception process.

**Priority:** Medium

---

### US-06: Fulfilment Inventory Validation

**Related Requirement:** FR-06

**User Story:**

As a fulfilment team member, I want allocated inventory to be validated before picking begins so that stock discrepancies can be identified early.

**Acceptance Criteria:**

- Given an order is assigned for fulfilment, when the fulfilment validation is performed, then the system should check the allocated inventory.
- Given sufficient stock is available, when validation succeeds, then the order should proceed to picking.
- Given insufficient stock is identified, when validation fails, then an inventory exception should be recorded.

**Priority:** High

---

### US-07: Inventory Exception Management

**Related Requirement:** FR-07

**User Story:**

As an inventory manager, I want inventory mismatch exceptions to be recorded and tracked so that recurring inventory issues can be investigated.

**Acceptance Criteria:**

- Given an inventory mismatch occurs, when the exception is generated, then it should be associated with the relevant order.
- Given an exception is recorded, when an authorised user accesses the exception record, then relevant exception details should be available.
- Given an exception is resolved, when its status is updated, then the resolution status should be recorded.

**Priority:** High

---

### US-08: Synchronisation Monitoring

**Related Requirement:** FR-08

**User Story:**

As a technical support user, I want delayed and failed inventory synchronisation events to be visible so that integration issues can be identified and investigated.

**Acceptance Criteria:**

- Given an inventory synchronisation event occurs, when it is processed, then its status should be logged.
- Given synchronisation exceeds an agreed delay threshold, when the threshold is breached, then the system should generate an alert.
- Given an update fails, when the failure is recorded, then the relevant event details should be available for investigation.

**Priority:** Medium

---

## 3. User Story Summary

| User Story ID | User Story | Related FR | Priority |
|---|---|---|---|
| US-01 | Inventory Availability Check | FR-01 | High |
| US-02 | Inventory Reservation | FR-02 | High |
| US-03 | Reservation Failure Handling | FR-03 | High |
| US-04 | Inventory Synchronisation | FR-04 | High |
| US-05 | Alternative Fulfilment Location | FR-05 | Medium |
| US-06 | Fulfilment Inventory Validation | FR-06 | High |
| US-07 | Inventory Exception Management | FR-07 | High |
| US-08 | Synchronisation Monitoring | FR-08 | Medium |

## 4. Definition of Done

A user story can be considered complete when:

- The functionality has been developed according to the approved requirement.
- All acceptance criteria have been tested.
- No critical defects remain unresolved.
- Relevant business stakeholders have reviewed the functionality.
- Required documentation has been updated.

## 5. Open Questions

| ID | Question | Responsible Stakeholder |
|---|---|---|
| UQ-01 | What is the approved reservation timeout? | Product Owner |
| UQ-02 | How many reservation retries should be allowed? | Product Owner / Technical Team |
| UQ-03 | What inventory synchronisation delay should trigger an alert? | Technical Team |
| UQ-04 | What rules determine alternative location priority? | Inventory Manager |
| UQ-05 | Who is authorised to resolve inventory exceptions? | Fulfilment Manager |

## 6. Disclaimer

Northstar Retail is a fictional organisation. These user stories and acceptance criteria are proposed portfolio artefacts and have not been approved or implemented by actual stakeholders.
