
# Business Analysis Documentation

This section contains the Business Analysis artefacts developed for the Northstar Retail Omnichannel Order Management System (OMS) case study.

## Project Overview

**Project:** Improving Inventory Accuracy and Reducing Order Cancellations in an Omnichannel Retail Business

**Industry:** Retail / E-commerce

**Domain:** Omnichannel Order Management, Inventory Management and Fulfilment

**Role:** Business Analyst

**Project Type:** Fictional portfolio case study using synthetic data

## Business Problem

Northstar Retail is experiencing order cancellations associated with inventory mismatches between checkout and fulfilment.

The synthetic dataset contains 12,000 orders over a 90-day period, including 960 cancellations. Of these, 336 are categorised as inventory mismatch cancellations.

The project investigates inventory validation, stock reservation, inventory synchronisation and fulfilment exception handling.

## Business Analysis Deliverables

### 1. Project Initiation and Stakeholder Analysis

| Document | Description |
|---|---|
| [Project Charter](project-charter.md) | Defines project objectives, scope, stakeholders and success criteria. |
| [Stakeholder Analysis](stakeholder-analysis.md) | Identifies key stakeholders, responsibilities and interests. |
| [Stakeholder Interview Guide](stakeholder-interview-guide.md) | Provides structured questions for stakeholder discovery and validation. |

### 2. Current-State Analysis and Problem Investigation

| Document | Description |
|---|---|
| [Business Analysis Report](business-analysis-report.md) | Presents the business problem, dataset findings and initial analysis. |
| [AS-IS Process](as-is-process.md) | Documents the provisional current-state order and fulfilment process. |
| [Root Cause Analysis](root-cause-analysis.md) | Uses Fishbone and Five Whys to investigate potential causes. |
| [Gap Analysis](gap-analysis.md) | Compares the current process with the proposed future state. |

### 3. Future-State Design and Requirements

| Document | Description |
|---|---|
| [TO-BE Process](to-be-process.md) | Defines the proposed improved order and inventory process. |
| [Business Requirements Document](business-requirements.md) | Defines business objectives and business requirements. |
| [Functional Requirements Document](functional-requirements.md) | Specifies the expected system behaviour. |
| [User Stories](user-stories.md) | Converts requirements into user-centred stories and acceptance criteria. |

### 4. Testing and Requirements Validation

| Document | Description |
|---|---|
| [UAT Test Cases](uat-test-cases.md) | Defines proposed user acceptance test scenarios and expected results. |
| [Requirements Traceability Matrix](requirements-traceability-matrix.md) | Maps business requirements to functional requirements, user stories and UAT cases. |

## Key Analytical Findings

| Metric | Result |
|---|---:|
| Total Orders | 12,000 |
| Cancelled Orders | 960 |
| Overall Cancellation Rate | 8% |
| Inventory Mismatch Cancellations | 336 |
| Mismatch Share of Cancellations | 35% |
| Mismatch Cancellations with Sync Delay Above 60 Minutes | 280 |
| Total Calculated Unit Shortfall | 425 |

## Proposed Business Improvement

The project proposes a 50% reduction in inventory mismatch cancellations, from 336 to 168 or fewer per comparable 90-day period.

This is a proposed target, not an achieved result.

## BA Skills Demonstrated

- Project scoping and charter development
- Stakeholder identification and interview planning
- AS-IS and TO-BE process modelling
- Business problem analysis
- Root cause analysis
- Gap analysis
- Business requirements elicitation and documentation
- Functional requirements specification
- User story development
- Acceptance criteria
- UAT planning
- Requirements traceability

## Project Limitations

- All project data is synthetic.
- The business process is illustrative and not validated against a live implementation.
- Root causes remain hypotheses pending further investigation.
- Stakeholder interviews have not been conducted.
- UAT cases have not been executed.
- Requirements and proposed improvements have not received actual stakeholder approval.

This case study demonstrates a structured Business Analysis approach from problem identification through requirements definition and proposed validation.
