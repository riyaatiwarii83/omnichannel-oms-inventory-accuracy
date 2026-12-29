
# TO-BE Process Analysis
## Proposed Improved Omnichannel Order and Inventory Management Process

| Document Detail | Description |
|---|---|
| Organisation | Northstar Retail (Fictional) |
| Project | Omnichannel OMS Inventory Accuracy |
| Document Type | TO-BE Process Analysis |
| Version | 1.0 |
| Status | Proposed Future-State Process |

---

## 1. Objective

The objective of the proposed TO-BE process is to improve inventory accuracy and reduce inventory mismatch cancellations by strengthening inventory synchronisation, stock validation, reservation and fulfilment controls.

The proposed process aims to ensure that orders are accepted only when the required inventory can be successfully allocated or reserved.

## 2. Proposed Business Improvements

| Current Process Area | Proposed Improvement | Expected Benefit |
|---|---|---|
| Inventory synchronisation | More timely inventory updates across channels | Reduced reliance on outdated stock information |
| Inventory validation | Validate available-to-promise stock before order confirmation | Better order acceptance decisions |
| Stock reservation | Implement atomic inventory reservation | Prevent conflicting stock allocations |
| Reservation failure | Reject or retry failed reservations using defined rules | Avoid accepting unfulfillable orders |
| Fulfilment validation | Revalidate allocated stock before picking | Earlier identification of stock discrepancies |
| Exception handling | Check alternative fulfilment locations where applicable | More opportunities to fulfil orders |

## 3. Proposed TO-BE Process Flow

```mermaid
flowchart TD
    A([Customer selects product]) --> B[Sales channel displays latest available inventory]
    B --> C[Customer places order]
    C --> D[OMS receives order request]
    D --> E[OMS validates available-to-promise inventory]
    E --> F{Sufficient inventory available?}

    F -->|No| G[Check alternative fulfilment locations]
    G --> H{Stock available elsewhere?}
    H -->|Yes| I[Select alternative location]
    H -->|No| J[Reject order or offer alternatives]
    J --> K[Notify customer]

    F -->|Yes| L[Attempt atomic inventory reservation]
    I --> L

    L --> M{Reservation successful?}
    M -->|No| N[Retry or check alternative location based on business rules]
    N --> O{Reservation successful after retry?}
    O -->|No| J
    O -->|Yes| P[Confirm order]

    M -->|Yes| P
    P --> Q[Allocate order for fulfilment]
    Q --> R[Revalidate allocated stock]
    R --> S{Stock available?}

    S -->|Yes| T[Pick, pack and dispatch]
    T --> U([Order fulfilled])

    S -->|No| V[Raise inventory exception]
    V --> W[Investigate and check alternative fulfilment]
    W --> X{Can order be fulfilled?}
    X -->|Yes| Q
    X -->|No| Y[Cancel order and notify customer]
    Y --> Z([Order closed])
```

## 4. Proposed Process Description

| Step | Activity | Responsible Actor / System | Expected Outcome |
|---|---|---|---|
| 1 | Customer selects product | Customer | Product selected |
| 2 | Latest available inventory is displayed | Sales Channel / Inventory System | Updated availability shown |
| 3 | Customer places order | Customer | Order request submitted |
| 4 | OMS receives order | OMS | Order request recorded |
| 5 | Available-to-promise inventory is validated | OMS | Stock availability evaluated |
| 6 | Alternative location is checked if stock is unavailable | OMS | Alternative fulfilment option identified |
| 7 | Inventory reservation is attempted atomically | OMS / Inventory System | Stock reserved without conflicting allocation |
| 8 | Reservation outcome is evaluated | OMS | Reservation confirmed or exception raised |
| 9 | Order is confirmed and allocated | OMS | Confirmed order assigned for fulfilment |
| 10 | Allocated stock is revalidated | OMS / Inventory System | Stock availability confirmed |
| 11 | Products are picked and packed | Fulfilment Team | Order prepared |
| 12 | Order is dispatched | Fulfilment Team | Order shipped |
| 13 | Exceptions are investigated | OMS / Fulfilment Team | Order fulfilled or cancellation handled |

## 5. Proposed Business Rules

| Rule ID | Business Rule |
|---|---|
| TBR-01 | An order must undergo inventory availability validation before confirmation. |
| TBR-02 | Inventory reservation must prevent multiple orders from allocating the same available stock. |
| TBR-03 | An order must not be confirmed as successfully reserved if the reservation attempt fails. |
| TBR-04 | Failed reservation attempts must follow defined retry and exception-handling rules. |
| TBR-05 | Alternative fulfilment locations may be considered when the preferred location cannot fulfil an order. |
| TBR-06 | Inventory synchronisation failures and delays must be monitored and escalated according to defined thresholds. |
| TBR-07 | Allocated inventory must be validated before fulfilment. |
| TBR-08 | Inventory mismatch exceptions must be recorded for investigation and reporting. |

## 6. Expected Business Benefits

The proposed process is expected to:

- Reduce inventory mismatch cancellations.
- Improve inventory availability accuracy across sales channels.
- Reduce conflicting inventory reservations.
- Identify fulfilment exceptions earlier.
- Reduce manual investigation and cancellation handling.
- Improve customer confidence in order availability.

These are expected benefits, not measured outcomes.

## 7. Proposed Success Measures

| KPI | Current Baseline | Proposed Target |
|---|---:|---:|
| Inventory mismatch cancellations | 336 per 90 days | 168 or fewer |
| Inventory mismatch cancellation share | 35% of cancellations | To be established after implementation |
| Inventory mismatch cancellation rate | 2.8% of all orders | 1.4% or lower |

The target of reducing inventory mismatch cancellations by 50% is a proposed project objective, not a guaranteed result.

## 8. Assumptions and Dependencies

- The OMS supports inventory validation and reservation functionality, or can be configured or extended to support it.
- Inventory availability data is accessible across relevant sales channels.
- Fulfilment locations provide sufficiently reliable inventory information.
- Business rules for alternative location allocation will be defined.
- Retry limits and exception-handling behaviour will be agreed with stakeholders.
- The proposed controls will be evaluated for performance and operational feasibility.

## 9. Conclusion

The proposed TO-BE process introduces stronger inventory validation, reservation and exception-handling controls throughout the order lifecycle.

By ensuring that stock is validated and successfully reserved before order confirmation, the business can reduce the risk of accepting orders that cannot be fulfilled.

The proposed process will serve as the foundation for detailed business requirements, functional requirements and user stories.

---

## 10. Disclaimer

Northstar Retail is a fictional organisation. This TO-BE process is a proposed future-state design created for portfolio demonstration purposes.

It has not been implemented or validated in a production OMS environment.
