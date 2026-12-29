
# Gap Analysis

## 1. Document Overview

**Project:** Northstar Retail – Omnichannel OMS Inventory Accuracy  
**Document:** Gap Analysis  
**Status:** Proposed – Pending Stakeholder Validation

## 2. Purpose

This gap analysis compares the documented current-state (AS-IS) process with the proposed future-state (TO-BE) process.

The objective is to identify process, system, data and monitoring improvements that may help reduce inventory mismatch cancellations.

The gaps below are based on the synthetic dataset analysis and provisional process assumptions. They are not confirmed production defects.

## 3. Current State vs Future State

| Area | AS-IS Process / Observed Condition | TO-BE Process / Proposed Improvement | Identified Gap |
|---|---|---|---|
| Inventory availability | Inventory displayed at checkout may differ from stock recorded at fulfilment. | Validate current available inventory before order confirmation. | Stronger inventory validation is required. |
| Stock reservation | The current process has not yet established whether reservation prevents competing orders from allocating the same stock. | Introduce reliable stock reservation. | Reservation behaviour needs validation and improvement. |
| Inventory synchronisation | 336 mismatch cancellations were associated with sync delays exceeding 30 minutes. | Introduce defined synchronisation thresholds and monitoring. | Delayed inventory updates require investigation and control. |
| Reservation failure | Failure-handling behaviour is not yet established. | Define retry, rejection and exception-handling rules. | Reservation failure scenarios need explicit business rules. |
| Alternative fulfilment | Alternative location selection behaviour is not yet established. | Evaluate eligible fulfilment locations when the original location lacks stock. | Alternative fulfilment rules need definition. |
| Fulfilment validation | All 336 mismatch cancellation records show insufficient stock at fulfilment relative to order quantity. | Revalidate inventory during fulfilment and record discrepancies. | Fulfilment-stage inventory discrepancies need controlled handling. |
| Exception management | Existing exception recording and ownership have not been validated. | Capture structured inventory exception records. | Exception visibility and ownership need confirmation. |
| Monitoring | Existing monitoring thresholds and escalation mechanisms have not been validated. | Introduce synchronisation monitoring and escalation rules. | Monitoring requirements need to be defined and validated. |

## 4. Key Gaps Identified

### Gap 1: Inventory Validation

**Observation:** The dataset contains inventory mismatch cancellations where recorded fulfilment stock was lower than checkout stock.

**Proposed action:** Validate inventory availability before order confirmation and define the rules for stock reservation.

### Gap 2: Inventory Synchronisation

**Observation:** All 336 inventory mismatch cancellations occurred in records with synchronisation delays above 30 minutes.

**Proposed action:** Investigate synchronisation performance and introduce monitoring against agreed thresholds.

**Note:** This is an association in the synthetic dataset, not proof that synchronisation delay caused the cancellations.

### Gap 3: Stock Reservation

**Observation:** The available evidence does not establish whether stock reservation is atomic or prevents concurrent allocation.

**Proposed action:** Validate the existing reservation mechanism and define expected behaviour for simultaneous orders.

### Gap 4: Fulfilment Exception Handling

**Observation:** All 336 mismatch cancellation records showed insufficient fulfilment stock relative to order quantity.

**Proposed action:** Introduce a defined process for fulfilment discrepancies, including exception recording and resolution ownership.

## 5. Recommended Improvement Priorities

| Priority | Improvement Area | Reason |
|---|---|---|
| High | Inventory validation and reservation | Directly addresses the inventory availability and allocation problem. |
| High | Synchronisation monitoring | All mismatch cancellations were associated with delays exceeding 30 minutes. |
| High | Fulfilment discrepancy handling | All mismatch cancellation records showed insufficient fulfilment stock. |
| Medium | Reservation failure handling | Establishes predictable behaviour when reservations fail. |
| Medium | Alternative fulfilment | May provide another fulfilment option when the original location lacks stock. |
| Medium | Exception management | Improves investigation and operational visibility. |

## 6. Expected Business Benefits

The proposed improvements are expected to:

- Reduce inventory mismatch cancellations.
- Improve consistency between displayed and fulfilment inventory.
- Reduce incorrect order confirmations.
- Improve inventory exception visibility.
- Support better fulfilment decisions.
- Improve the customer order experience.

## 7. Proposed Success Measure

The project proposes reducing inventory mismatch cancellations by 50%.

| Metric | Baseline | Proposed Target |
|---|---:|---:|
| Inventory mismatch cancellations per 90-day period | 336 | 168 or fewer |
| Reduction target | — | 50% |

The target is proposed and has not been achieved or validated through implementation.

## 8. Open Questions

1. What inventory synchronisation mechanism is currently used?
2. Does the OMS reserve stock at order placement or at another stage?
3. How are simultaneous stock reservation requests handled?
4. Are alternative fulfilment locations automatically evaluated?
5. Which team owns fulfilment inventory discrepancies?
6. What monitoring thresholds should trigger an alert?

## 9. Conclusion

The analysis identifies inventory validation, stock reservation, synchronisation monitoring and fulfilment exception handling as key areas for further investigation.

The proposed future-state process addresses these areas through stronger inventory controls, defined exception handling and improved monitoring.

The identified gaps and recommended improvements require stakeholder and technical validation before implementation.

## 10. Disclaimer

This document is part of a fictional omnichannel retail portfolio case study. The dataset is synthetic, and the current-state observations and proposed improvements have not been validated against a live OMS.
