
# Business Requirements Document (BRD)
## Improving Inventory Accuracy and Reducing Order Cancellations

| Document Detail | Description |
|---|---|
| Organisation | Northstar Retail (Fictional) |
| Project | Omnichannel OMS Inventory Accuracy |
| Document Type | Business Requirements Document |
| Version | 1.0 |
| Status | Draft — Proposed Requirements |

---

## 1. Introduction

### 1.1 Purpose

This document defines the business requirements for improving inventory accuracy and reducing inventory mismatch cancellations across Northstar Retail's omnichannel operations.

The requirements are based on the synthetic dataset analysis, provisional AS-IS process, root cause investigation hypotheses and proposed TO-BE process.

### 1.2 Business Background

Northstar Retail operates through multiple sales channels, including its website, mobile application and physical stores.

Analysis of the synthetic dataset identified 336 inventory mismatch cancellations out of 960 total cancellations.

The findings indicate a potential gap between inventory availability at checkout and stock available at fulfilment.

The project aims to improve inventory validation, stock reservation, synchronisation and exception handling.

## 2. Business Objectives

| Objective ID | Business Objective | Success Measure |
|---|---|---|
| BO-01 | Reduce inventory mismatch cancellations | Reduce from 336 to 168 or fewer per comparable 90-day period |
| BO-02 | Improve inventory availability accuracy | Reduce discrepancies between displayed and fulfilment stock |
| BO-03 | Prevent conflicting stock allocations | Ensure concurrent orders cannot reserve the same available inventory |
| BO-04 | Improve exception handling | Identify and manage inventory-related order exceptions systematically |
| BO-05 | Improve customer experience | Reduce cancellations caused by insufficient inventory |

## 3. Stakeholders

| Stakeholder | Responsibility |
|---|---|
| Business Sponsor | Approves business objectives and outcomes |
| Product Owner | Defines product priorities and business rules |
| Inventory Manager | Oversees inventory accuracy and stock management |
| Fulfilment Manager | Oversees picking, allocation and fulfilment |
| Customer Service Manager | Handles customer communication and cancellation issues |
| Technical / Integration Team | Supports OMS functionality and system integrations |
| Business Analyst | Elicits, analyses and documents business requirements |

## 4. Business Requirements

### BR-01: Inventory Availability Validation

The business requires the OMS to validate inventory availability before confirming an order.

**Business rationale:** Prevent orders from being confirmed when the required stock is unavailable.

**Priority:** High

### BR-02: Inventory Reservation

The business requires inventory to be reserved against an order to prevent the same available stock from being allocated to multiple orders.

**Business rationale:** Reduce conflicting stock allocations and overselling.

**Priority:** High

### BR-03: Reservation Failure Handling

The business requires failed inventory reservation attempts to be handled through defined retry, alternative allocation or order rejection rules.

**Business rationale:** Prevent unsuccessful reservations from being treated as confirmed stock allocations.

**Priority:** High

### BR-04: Inventory Synchronisation

The business requires timely and consistent inventory updates across all relevant sales channels.

**Business rationale:** Reduce reliance on outdated inventory availability information.

**Priority:** High

### BR-05: Alternative Fulfilment Location

The business requires the OMS to support checking alternative fulfilment locations when the preferred location cannot fulfil an order, subject to business allocation rules.

**Business rationale:** Improve the opportunity to fulfil orders without unnecessary cancellations.

**Priority:** Medium

### BR-06: Fulfilment Inventory Validation

The business requires inventory availability to be validated before fulfilment activities proceed.

**Business rationale:** Identify inventory discrepancies before picking and dispatch.

**Priority:** High

### BR-07: Inventory Exception Management

The business requires inventory mismatch exceptions to be recorded, tracked and made available for investigation.

**Business rationale:** Improve visibility into recurring inventory issues.

**Priority:** High

### BR-08: Inventory Synchronisation Monitoring

The business requires delayed or failed inventory synchronisation events to be monitored and escalated according to agreed thresholds.

**Business rationale:** Enable timely identification and resolution of synchronisation issues.

**Priority:** Medium

## 5. Functional Scope

The proposed solution should support:

- Inventory availability validation during order processing.
- Inventory reservation against orders.
- Handling of unsuccessful reservation attempts.
- Inventory updates across sales channels.
- Alternative fulfilment location checks.
- Fulfilment-stage inventory validation.
- Inventory exception recording and reporting.
- Synchronisation monitoring and escalation.

## 6. Non-Functional Business Expectations

| Requirement ID | Requirement | Expected Outcome |
|---|---|---|
| NFR-01 | Performance | Inventory validation and reservation should complete within agreed response-time thresholds. |
| NFR-02 | Reliability | Inventory reservation should prevent conflicting allocations during concurrent transactions. |
| NFR-03 | Availability | Inventory services should meet agreed business availability targets. |
| NFR-04 | Monitoring | Synchronisation failures and delays should be traceable and reportable. |
| NFR-05 | Auditability | Inventory reservations, adjustments and exceptions should be traceable. |

Specific performance and availability thresholds will be established with stakeholders and technical teams.

## 7. Out of Scope

The following are excluded from the initial project scope:

- Complete replacement of the existing OMS.
- Redesign of the entire retail supply chain.
- Supplier procurement and vendor management changes.
- Changes to product pricing and promotional rules.
- Customer loyalty programme changes.
- Full warehouse automation implementation.

## 8. Dependencies and Constraints

- Availability of reliable inventory data.
- Existing OMS inventory and reservation capabilities.
- Integration support across sales channels.
- Agreement on inventory allocation and reservation rules.
- Availability of fulfilment location data.
- Technical feasibility and performance considerations.

## 9. Assumptions

- The OMS can support inventory validation and reservation functionality.
- Relevant sales channels can receive inventory updates.
- Business stakeholders will define reservation and exception-handling rules.
- Alternative fulfilment locations can be considered where operationally feasible.
- Proposed requirements will undergo technical and business validation.

## 10. Requirement Traceability

| Business Objective | Related Requirements |
|---|---|
| BO-01: Reduce cancellations | BR-01, BR-02, BR-03, BR-06 |
| BO-02: Improve inventory accuracy | BR-01, BR-04, BR-06 |
| BO-03: Prevent conflicting allocations | BR-02, BR-03 |
| BO-04: Improve exception handling | BR-03, BR-07, BR-08 |
| BO-05: Improve customer experience | BR-01, BR-03, BR-05, BR-06 |

## 11. Acceptance and Approval

The proposed requirements should be reviewed and validated by the relevant business and technical stakeholders before implementation.

| Role | Approval Status |
|---|---|
| Business Sponsor | Pending |
| Product Owner | Pending |
| Inventory Manager | Pending |
| Fulfilment Manager | Pending |
| Technical Team | Pending |

## 12. Conclusion

This BRD establishes the business requirements for improving inventory availability, stock reservation and order fulfilment controls.

The requirements provide a foundation for detailed functional specifications, user stories and user acceptance testing.

---

## 13. Disclaimer

Northstar Retail is a fictional organisation. All scenarios, business requirements and project information are synthetic and created for portfolio demonstration purposes.

These requirements are proposed and have not been approved by actual business stakeholders or implemented in a production environment.
