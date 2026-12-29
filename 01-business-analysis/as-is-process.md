
# AS-IS Process Analysis
## Omnichannel Order Placement and Inventory Fulfilment

| Document Detail | Description |
|---|---|
| Organisation | Northstar Retail (Fictional) |
| Project | Omnichannel OMS Inventory Accuracy |
| Document Type | AS-IS Process Analysis |
| Version | 1.0 |
| Status | Provisional — Requires Validation |

---

## 1. Process Objective

The objective of this document is to describe the existing order lifecycle, from customer order placement to fulfilment or cancellation.

The analysis focuses on understanding how inventory availability is checked, how stock reservation is handled, and how inventory discrepancies may affect order fulfilment.

**Note:** This is a provisional process model based on the fictional project scenario. Actual system behaviour and business rules have not been validated through stakeholder interviews.

## 2. Process Scope

**Process Start:** Customer selects a product and initiates an order.

**Process End:** Order is successfully fulfilled or cancelled due to an inventory-related exception.

### Actors Involved

| Actor / System | Responsibility |
|---|---|
| Customer | Selects products and places orders |
| Sales Channel | Displays product availability and captures orders |
| Order Management System (OMS) | Processes orders and coordinates fulfilment |
| Inventory System | Maintains inventory availability information |
| Fulfilment Team | Picks and verifies ordered products |
| Customer Service Team | Handles order exceptions and customer communication |

## 3. AS-IS Process Flow

The following diagram represents a provisional view of the order lifecycle.

```mermaid
flowchart TD
    A([Customer selects product]) --> B[Sales channel displays availability]
    B --> C[Customer places order]
    C --> D[OMS receives order]
    D --> E[OMS checks inventory availability]
    E --> F{Sufficient inventory available?}

    F -->|No| G[Order rejected or exception raised]
    G --> H[Customer notified]

    F -->|Yes| I[Order proceeds to reservation / confirmation]
    I --> J[Order assigned for fulfilment]
    J --> K[Fulfilment team picks products]
    K --> L{Required stock available?}

    L -->|Yes| M[Order packed and dispatched]
    M --> N([Order fulfilled])

    L -->|No| O[Inventory mismatch exception]
    O --> P[Order investigated / cancellation]
    P --> Q[Customer notified]
    Q --> R([Order cancelled])
```

## 4. Process Description

| Step | Activity | Responsible Actor / System | Expected Outcome |
|---|---|---|---|
| 1 | Customer selects a product | Customer | Product selected |
| 2 | Product availability is displayed | Sales Channel | Inventory information shown |
| 3 | Customer places an order | Customer | Order submitted |
| 4 | Order is received | OMS | Order recorded |
| 5 | Inventory availability is checked | OMS / Inventory System | Stock availability evaluated |
| 6 | Inventory reservation or confirmation is attempted | OMS | Stock allocated or exception raised |
| 7 | Order is assigned for fulfilment | OMS | Fulfilment location selected |
| 8 | Products are picked and verified | Fulfilment Team | Physical stock checked |
| 9 | Fulfilment outcome is determined | Fulfilment Team / OMS | Order fulfilled or exception raised |
| 10 | Exception is handled | OMS / Customer Service | Order investigated or cancelled |

## 5. Potential Process Gaps for Investigation

The following areas require further investigation:

### 5.1 Inventory Availability

- Is the inventory displayed at checkout sufficiently up to date?
- Does the OMS use the latest available stock information?
- Are inventory updates delayed across sales channels?

### 5.2 Inventory Reservation

- At what stage is inventory reserved?
- Is stock reservation completed before an order is confirmed?
- Can multiple orders compete for the same available inventory?
- What happens when reservation fails?

### 5.3 Fulfilment Validation

- Is inventory validated again before picking?
- Are stock discrepancies recorded systematically?
- What happens when the fulfilment location cannot provide the requested quantity?

### 5.4 Exception Handling

- Are inventory mismatch cancellations automatically detected?
- Are orders reassigned to alternative fulfilment locations?
- Are recurring discrepancies escalated for investigation?

## 6. Data-Driven Observations

The synthetic dataset provides the following context for the process investigation:

| Observation | Result |
|---|---:|
| Inventory mismatch cancellations | 336 |
| Mismatch cancellations with sync delay above 30 minutes | 336 |
| Mismatch cancellations with insufficient fulfilment stock | 336 |
| Calculated stock shortfall | 425 units |

These observations highlight the importance of investigating inventory synchronisation, reservation and fulfilment validation.

They do not independently establish the root cause of the problem.

## 7. Assumptions and Validation Requirements

| Assumption | Validation Required |
|---|---|
| Inventory availability is checked during order processing | Confirm OMS validation rules |
| Inventory reservation occurs before fulfilment | Confirm reservation trigger |
| Inventory data is synchronised across channels | Confirm integration design and frequency |
| Fulfilment teams perform stock verification | Confirm operational procedure |
| Orders may be cancelled when stock is insufficient | Confirm exception-handling rules |

## 8. Conclusion

The provisional AS-IS process identifies order placement, inventory validation, stock reservation and fulfilment as critical stages for further investigation.

The next phase will examine the potential causes of inventory mismatch cancellations and identify improvements to the order and inventory management process.

---

## 9. Disclaimer

Northstar Retail is a fictional organisation. This process map is a simulated business analysis artefact created for portfolio demonstration purposes.

The process flow represents a proposed investigation model and has not been validated against an actual OMS implementation or stakeholder interviews.
