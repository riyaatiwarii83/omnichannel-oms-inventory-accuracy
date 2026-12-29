
# User Acceptance Testing (UAT) Test Cases

## 1. Document Overview

**Project:** Northstar Retail – Omnichannel OMS Inventory Accuracy  
**Document:** User Acceptance Testing (UAT) Test Cases  
**Status:** Proposed – Not Executed  
**Version:** 1.1  
**Data:** Synthetic project scenarios

## 2. UAT Objective

The objective of UAT is to validate whether the proposed future-state inventory and order management processes meet the documented business and functional requirements.

These test cases are designed to verify inventory availability checks, stock reservation, inventory synchronisation, fulfilment validation, exception handling and monitoring.

**Important:** These are proposed test cases for a portfolio case study. They have not been executed against a live OMS.

## 3. Entry Criteria

- Business and functional requirements have been reviewed.
- The proposed TO-BE process has been documented.
- Test scenarios and expected results have been defined.
- A suitable test environment and representative test data are available.
- Relevant business stakeholders are available to participate in UAT.

## 4. UAT Test Cases

### UAT-01: Successful Order Placement with Sufficient Inventory

**Mapped requirements:** BR-01, BR-02, FR-01, FR-02, US-01, US-02

**Preconditions:**
- A product is available for sale.
- Available inventory is greater than or equal to the requested quantity.

**Test steps:**
1. Select a product with sufficient available inventory.
2. Add the product to the cart.
3. Proceed to checkout.
4. Submit the order.
5. Review the order confirmation and inventory reservation.

**Expected result:**
- The OMS validates inventory availability.
- The requested quantity is successfully reserved.
- The order is accepted and confirmed.
- Reserved inventory is no longer available for allocation to another order.

**Status:** Not Executed

---

### UAT-02: Order Placement with Insufficient Inventory

**Mapped requirements:** BR-01, FR-01, US-01

**Preconditions:**
- The requested order quantity exceeds available inventory.

**Test steps:**
1. Select a product with insufficient available inventory.
2. Add the product to the cart.
3. Attempt to place the order.
4. Review the OMS response.

**Expected result:**
- The OMS identifies insufficient inventory.
- The order is not confirmed with an invalid stock allocation.
- The customer receives an appropriate availability message or alternative option.
- The failed attempt is handled according to the defined business rules.

**Status:** Not Executed

---

### UAT-03: Concurrent Orders for the Last Available Unit

**Mapped requirements:** BR-02, FR-02, US-02

**Preconditions:**
- Only one unit of a product is available.
- Two customers attempt to order the same product.

**Test steps:**
1. Initiate an order for the product from Customer A.
2. Initiate an order for the same product from Customer B before the first transaction completes.
3. Complete both order attempts.
4. Review the inventory reservation records.

**Expected result:**
- Only one order successfully reserves the last available unit.
- The same unit is not allocated to both orders.
- The unsuccessful order receives an appropriate stock availability response.
- Inventory remains consistent with the successful reservation.

**Status:** Not Executed

---

### UAT-04: Inventory Reservation Failure

**Mapped requirements:** BR-03, FR-03, US-03

**Preconditions:**
- A product is displayed as available.
- The inventory reservation operation fails.

**Test steps:**
1. Attempt to place an order for the product.
2. Simulate or trigger a reservation failure in the test environment.
3. Review the OMS response.
4. Check whether the configured retry or failure-handling process is initiated.

**Expected result:**
- The OMS identifies the reservation failure.
- The order is not incorrectly confirmed as successfully reserved.
- The configured retry or exception-handling process is followed.
- The failure is recorded for investigation.

**Status:** Not Executed

---

### UAT-05: Delayed Inventory Synchronisation

**Mapped requirements:** BR-04, FR-04, US-04

**Preconditions:**
- Inventory data is available from the source system.
- The inventory update is delayed beyond the configured threshold.

**Test steps:**
1. Update inventory in the source system.
2. Observe the inventory synchronisation process.
3. Check the inventory information received by the OMS.
4. Review the delay and monitoring records.

**Expected result:**
- The delay is detected according to the configured monitoring rules.
- The OMS does not silently treat stale inventory information as a successfully updated record.
- The relevant exception or alert is recorded.
- The inventory update is processed according to the agreed recovery rules.

**Status:** Not Executed

---

### UAT-06: Alternative Fulfilment Location

**Mapped requirements:** BR-05, FR-05, US-05

**Preconditions:**
- The originally selected fulfilment location does not have sufficient stock.
- Another eligible fulfilment location has sufficient stock.

**Test steps:**
1. Place an order for a product.
2. Make the original fulfilment location unavailable for the requested quantity.
3. Allow the OMS to evaluate alternative fulfilment locations.
4. Review the selected location and order outcome.

**Expected result:**
- The OMS identifies an eligible alternative location.
- The alternative location meets the required inventory conditions.
- Inventory is reserved at the selected location.
- The order proceeds according to the fulfilment rules.

**Status:** Not Executed

---

### UAT-07: Inventory Discrepancy During Fulfilment

**Mapped requirements:** BR-06, FR-06, US-06

**Preconditions:**
- An order has been confirmed and inventory has been reserved.
- The fulfilment location reports insufficient physical stock during picking.

**Test steps:**
1. Open the confirmed order in the fulfilment process.
2. Attempt to pick the requested quantity.
3. Report the stock discrepancy.
4. Review the OMS response and order status.

**Expected result:**
- The discrepancy is identified.
- The system follows the defined exception-handling process.
- The order is not incorrectly marked as fully fulfilled.
- The discrepancy is recorded for investigation and resolution.

**Status:** Not Executed

---

### UAT-08: Inventory Exception Recording

**Mapped requirements:** BR-07, FR-07, US-07

**Preconditions:**
- An inventory-related exception occurs during order processing or fulfilment.

**Test steps:**
1. Trigger an inventory-related exception.
2. Open the relevant exception or monitoring record.
3. Review the information captured.

**Expected result:**
- The exception is recorded.
- The record contains relevant information such as order reference, product, fulfilment location, exception type and timestamp, where available.
- The exception can be reviewed by the appropriate operational team.

**Status:** Not Executed

---

### UAT-09: Inventory Synchronisation Monitoring and Alerting

**Mapped requirements:** BR-08, FR-08, US-08

**Preconditions:**
- Inventory synchronisation monitoring is configured.
- A delay or failed update can be simulated.

**Test steps:**
1. Trigger an inventory synchronisation delay or failed update.
2. Observe the monitoring mechanism.
3. Review the alert or escalation record.
4. Verify whether the responsible team can identify the affected process.

**Expected result:**
- The monitoring mechanism detects the configured exception.
- An alert or escalation is generated according to the agreed threshold.
- The relevant team can identify the issue and investigate it.

**Status:** Not Executed

## 5. Test Summary

| Test Case | Scenario | Status |
|---|---|---|
| UAT-01 | Successful order placement | Not Executed |
| UAT-02 | Insufficient inventory | Not Executed |
| UAT-03 | Concurrent stock reservation | Not Executed |
| UAT-04 | Reservation failure | Not Executed |
| UAT-05 | Delayed inventory synchronisation | Not Executed |
| UAT-06 | Alternative fulfilment location | Not Executed |
| UAT-07 | Fulfilment inventory discrepancy | Not Executed |
| UAT-08 | Exception recording | Not Executed |
| UAT-09 | Synchronisation monitoring | Not Executed |

## 6. UAT Exit Criteria

UAT may be considered complete when:

- All critical test cases have been executed.
- Expected and actual results have been documented.
- Critical defects have been resolved or formally accepted.
- Failed test cases have been retested.
- Relevant business stakeholders have reviewed the results.
- Business acceptance has been formally recorded.

## 7. Open Questions

The following points require business or technical validation before execution:

1. What is the agreed inventory synchronisation threshold?
2. How many reservation retries should be permitted?
3. What should happen when no alternative fulfilment location is available?
4. At what stage should inventory be revalidated during fulfilment?
5. Which team owns inventory exception resolution?
6. What information is mandatory in an inventory exception record?

## 8. Disclaimer

This document is a proposed UAT artefact created for a fictional omnichannel retail case study. The scenarios and expected results are illustrative. No live system testing, stakeholder sign-off or production validation has been performed.
