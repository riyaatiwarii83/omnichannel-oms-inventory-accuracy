
# Root Cause Analysis (RCA)
## Investigating Inventory Mismatch Cancellations in an Omnichannel Retail Business

| Document Detail | Description |
|---|---|
| Organisation | Northstar Retail (Fictional) |
| Project | Omnichannel OMS Inventory Accuracy |
| Document Type | Root Cause Analysis |
| Version | 1.0 |
| Status | Initial Investigation — Root Cause Not Confirmed |

---

## 1. Objective

The objective of this analysis is to investigate potential reasons behind inventory mismatch cancellations and identify the process, system and operational factors that may contribute to the problem.

The analysis builds on the findings from the synthetic dataset and the provisional AS-IS process map.

The goal is to identify areas requiring further investigation before defining future-state improvements and business requirements.

## 2. Problem Statement

During the 90-day analysis period, 336 out of 960 cancelled orders were categorised as inventory mismatch cancellations.

All 336 records showed insufficient stock at fulfilment compared with the requested order quantity.

Additionally, all 336 records were associated with inventory synchronisation delays exceeding 30 minutes.

This indicates a potential gap between inventory availability at order placement and stock availability at fulfilment.

However, the available dataset does not establish the exact reason for this discrepancy.

## 3. Evidence Available

| Finding | Observation |
|---|---:|
| Total orders | 12,000 |
| Total cancelled orders | 960 |
| Inventory mismatch cancellations | 336 |
| Mismatch share of cancellations | 35% |
| Mismatch cancellations with sync delay above 30 minutes | 336 |
| Mismatch cancellations with insufficient fulfilment stock | 336 |
| Calculated stock shortfall | 425 units |

### Initial Interpretation

The findings suggest that inventory synchronisation and stock reservation should be priority areas for investigation.

The analysis does not establish whether synchronisation delays, reservation failures, concurrent orders, inventory adjustments or other factors are responsible.

## 4. Fishbone Analysis (Ishikawa)

Fishbone analysis helps organise possible causes of a business problem into logical categories.

The following categories are being investigated:

```mermaid
flowchart TD
    A["Inventory Mismatch Cancellations"]

    A --- B["Process"]
    A --- C["Technology"]
    A --- D["Data"]
    A --- E["People"]
    A --- F["Business Rules"]
    A --- G["Monitoring"]

    B --- B1["Reservation timing"]
    B --- B2["Order validation"]
    B --- B3["Exception handling"]

    C --- C1["Sync delays"]
    C --- C2["Integration failures"]
    C --- C3["Concurrent transactions"]

    D --- D1["Inventory accuracy"]
    D --- D2["Stale stock information"]
    D --- D3["Stock adjustment records"]

    E --- E1["Manual stock updates"]
    E --- E2["Operational procedures"]
    E --- E3["Training gaps"]

    F --- F1["Reservation rules"]
    F --- F2["Safety stock settings"]
    F --- F3["Allocation rules"]

    G --- G1["Sync failure alerts"]
    G --- G2["Inventory discrepancy reports"]
    G --- G3["Exception escalation"]
```

### 4.1 Potential Causes and Validation Approach

| Category | Potential Cause | Evidence Required |
|---|---|---|
| Process | Stock reservation may happen too late | Order lifecycle and reservation timestamps |
| Process | Inventory may not be revalidated before fulfilment | OMS validation rules and order logs |
| Technology | Inventory synchronisation may be delayed | Integration logs and sync timestamps |
| Technology | Concurrent orders may compete for the same stock | Transaction and reservation logs |
| Data | Inventory records may not reflect actual stock | Inventory adjustment and stock audit records |
| People | Manual stock updates may introduce discrepancies | Operational procedures and adjustment history |
| Business Rules | Reservation or safety stock rules may be insufficient | Inventory configuration and business rules |
| Monitoring | Sync failures may not be detected promptly | Monitoring dashboards and alert history |

These are possible causes, not confirmed findings.

## 5. Five Whys Analysis

The Five Whys technique helps investigate a problem by repeatedly asking why it occurs.

### Problem

Orders are accepted but later cancelled because insufficient inventory is available at fulfilment.

| Level | Investigation Question | Current Understanding |
|---|---|---|
| Why 1? | Why are orders cancelled after being accepted? | Fulfilment stock is insufficient for the requested quantity in the affected records. |
| Why 2? | Why is fulfilment stock insufficient? | Stock available at fulfilment is lower than the stock information associated with the order. |
| Why 3? | Why does the stock information differ? | Inventory synchronisation delay, stock movements or reservation issues may contribute. |
| Why 4? | Why might these factors not be controlled? | Reservation timing, validation controls and exception handling require investigation. |
| Why 5? | Why might the existing controls be inadequate? | The underlying system configuration, business rules and operational controls have not yet been established. |

### Important Interpretation

The Five Whys exercise has identified unanswered questions rather than a confirmed root cause.

Further evidence is needed to determine whether the issue originates in inventory synchronisation, reservation logic, order validation, stock accuracy or a combination of factors.

## 6. Priority Areas for Further Investigation

Based on the available evidence, the following areas should receive priority:

### Priority 1: Inventory Reservation

Investigate:
- When stock is reserved in the order lifecycle.
- Whether reservations are completed atomically.
- How concurrent orders are handled.
- What happens when a reservation attempt fails.

### Priority 2: Inventory Synchronisation

Investigate:
- How frequently inventory is synchronised.
- Whether updates are event-based or scheduled.
- How delayed and failed updates are handled.
- Whether all sales channels receive consistent inventory information.

### Priority 3: Order Validation

Investigate:
- Whether stock is validated before order confirmation.
- Whether stock is revalidated before fulfilment.
- How insufficient stock exceptions are handled.
- Whether orders can be reassigned to alternative fulfilment locations.

## 7. Root Cause Validation Plan

| Investigation Activity | Evidence / Output Expected |
|---|---|
| Review OMS order lifecycle | Confirmed order processing stages |
| Review reservation configuration | Reservation triggers and business rules |
| Analyse inventory synchronisation logs | Actual update frequency and delay patterns |
| Review inventory transaction history | Stock movements and concurrent reservations |
| Interview fulfilment stakeholders | Operational challenges and exception procedures |
| Review cancellation exceptions | Reasons for inventory mismatch cancellations |

## 8. Expected Outcome

The investigation should establish:

1. The stage at which inventory discrepancies arise.
2. Whether inventory synchronisation contributes to the problem.
3. Whether stock reservation controls are effective.
4. Whether additional inventory validation is required.
5. Which business and system requirements should be introduced.

## 9. Conclusion

The initial analysis identifies inventory synchronisation, stock reservation and order validation as important areas for investigation.

Although all inventory mismatch cancellations in the synthetic dataset are associated with synchronisation delays exceeding 30 minutes, this association alone does not establish causation.

The root cause must be validated through process investigation, system evidence and stakeholder input before a solution is recommended.

---

## 10. Disclaimer

Northstar Retail is a fictional organisation. All data, scenarios and analytical observations are synthetic and created for portfolio demonstration purposes.

No actual stakeholder interviews, system log reviews or production investigations have been conducted. All potential causes are investigative hypotheses rather than verified findings.
