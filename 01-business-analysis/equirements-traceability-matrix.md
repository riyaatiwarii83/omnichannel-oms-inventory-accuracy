
# Requirements Traceability Matrix (RTM)

## 1. Document Overview

**Project:** Northstar Retail – Omnichannel OMS Inventory Accuracy  
**Document:** Requirements Traceability Matrix  
**Status:** Proposed – Pending Validation

## 2. Purpose

The Requirements Traceability Matrix establishes a connection between business requirements, functional requirements, user stories and UAT test cases.

It helps ensure that:
- Every business requirement is addressed by a functional requirement.
- Functional requirements are represented through user stories.
- Requirements can be validated through appropriate UAT scenarios.
- Missing requirements and testing gaps can be identified.

## 3. Requirements Traceability

| Business Requirement | Functional Requirement | User Story | UAT Test Case | Coverage |
|---|---|---|---|---|
| BR-01: Validate inventory before order confirmation | FR-01: Inventory availability validation | US-01: Check inventory availability | UAT-01, UAT-02 | Covered |
| BR-02: Prevent duplicate stock allocation | FR-02: Inventory reservation | US-03: Prevent concurrent allocation | UAT-01, UAT-03 | Covered |
| BR-03: Handle failed reservations | FR-03: Reservation failure handling | US-04: Handle reservation failure | UAT-04 | Covered |
| BR-04: Maintain timely inventory updates | FR-04: Inventory synchronisation | US-05: Identify delayed inventory updates | UAT-05 | Covered |
| BR-05: Support alternative fulfilment locations | FR-05: Alternative location selection | US-06: Find alternative fulfilment location | UAT-06 | Covered |
| BR-06: Validate inventory during fulfilment | FR-06: Fulfilment inventory validation | US-07: Identify fulfilment discrepancy | UAT-07 | Covered |
| BR-07: Record inventory exceptions | FR-07: Exception recording | US-08: Record inventory exceptions | UAT-08 | Covered |
| BR-08: Monitor inventory synchronisation | FR-08: Synchronisation monitoring | US-05: Identify delayed inventory updates | UAT-05, UAT-09 | Covered |

## 4. Traceability Summary

| Artefact | Count |
|---|---:|
| Business Requirements | 8 |
| Functional Requirements | 8 |
| User Stories | 8 |
| UAT Test Cases | 9 |

## 5. Coverage Observations

- All eight documented business requirements are mapped to functional requirements.
- Each functional requirement has a corresponding user story.
- All documented business requirements have at least one mapped UAT test case.
- UAT-03 specifically validates concurrent reservation behaviour.
- UAT-05 and UAT-09 validate different aspects of inventory synchronisation: delayed updates and monitoring.
- Reservation failure, alternative fulfilment, fulfilment validation and exception recording have dedicated test scenarios.

## 6. Items Requiring Validation

The following items remain subject to stakeholder and technical review:

1. Confirmation that the functional requirements fully address the business requirements.
2. Validation of user story wording and acceptance criteria.
3. Confirmation of the expected system behaviour for reservation failures.
4. Agreement on synchronisation thresholds and escalation rules.
5. Confirmation of alternative fulfilment selection logic.
6. Review and approval of UAT scenarios by business stakeholders.

## 7. Approval Status

| Role | Review Status |
|---|---|
| Business Analyst | Portfolio documentation prepared |
| Product Owner | Pending |
| Inventory Manager | Pending |
| Fulfilment Manager | Pending |
| Technical Team | Pending |

## 8. Disclaimer

This RTM is created for a fictional omnichannel retail case study using synthetic data and proposed requirements. It has not been reviewed or approved by actual business stakeholders.
