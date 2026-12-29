# Inventory Mismatch Exception Handling SOP

**Project:** Northstar Retail – Omnichannel OMS  
**Document Type:** Standard Operating Procedure (SOP)  
**Version:** 1.0  
**Status:** Proposed Portfolio Documentation

## 1. Purpose

This Standard Operating Procedure (SOP) defines the process for identifying, recording, investigating and resolving inventory mismatch exceptions during order fulfilment.

The objective is to minimise fulfilment disruptions, improve inventory accuracy and ensure that inventory discrepancies are handled consistently.

## 2. Scope

This procedure applies to inventory mismatch exceptions identified during:

- Order processing
- Inventory reservation
- Order picking and fulfilment
- Inventory synchronisation
- Stock verification

## 3. Intended Audience

- Inventory Managers
- Warehouse and Fulfilment Teams
- Store Operations Teams
- Customer Support Teams
- OMS Support Teams

## 4. Definition of Inventory Mismatch

An inventory mismatch occurs when the stock quantity reflected in the OMS differs from the quantity available at the assigned fulfilment location.

Example:

| Parameter | Quantity |
|---|---:|
| Inventory at Checkout | 10 |
| Inventory at Fulfilment | 7 |
| Inventory Shortfall | 3 |

In this example, the fulfilment location has three fewer units than the quantity reflected at checkout.

## 5. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| Fulfilment Associate | Identifies and reports stock discrepancies. |
| Inventory Manager | Verifies stock records and coordinates corrections. |
| OMS Support Team | Investigates system-related inventory issues. |
| Technical Team | Investigates synchronisation and integration failures. |
| Customer Support Team | Handles customer communication when an order is affected. |

## 6. Exception Handling Procedure

### Step 1: Identify the Exception

- Identify the order affected by the inventory mismatch.
- Record the relevant SKU and fulfilment location.
- Confirm the quantity required for fulfilment.
- Compare the system quantity with the available stock quantity.

### Step 2: Verify Inventory

- Check the physical stock or latest verified stock record.
- Review recent inventory movements.
- Check whether stock has already been reserved for other orders.
- Confirm whether the discrepancy is genuine.

### Step 3: Record the Exception

Capture the following information:

| Field | Description |
|---|---|
| Order ID | Unique order reference |
| SKU ID | Affected product identifier |
| Fulfilment Location | Warehouse or store handling the order |
| Required Quantity | Quantity needed for fulfilment |
| Available Quantity | Quantity available at fulfilment |
| Shortfall | Difference between required and available quantity |
| Detection Timestamp | Date and time the issue was identified |
| Exception Status | Open, Under Investigation, Resolved or Escalated |

### Step 4: Investigate the Root Cause

Review the following possible causes:

- Delayed inventory synchronisation.
- Incorrect stock movement records.
- Reservation conflicts.
- Incorrect SKU or location mapping.
- Unrecorded inventory adjustments.
- Integration or system processing failures.

The investigation should identify the actual cause rather than assume that every mismatch is caused by synchronisation delays.

### Step 5: Determine the Resolution

Based on the investigation, the responsible team should evaluate the appropriate action:

- Allocate stock from an approved alternative fulfilment location.
- Correct inventory records after verification and authorisation.
- Retry a failed synchronisation process using the approved procedure.
- Escalate unresolved system or integration issues.
- Process the order according to the approved cancellation or exception policy if fulfilment is not possible.

### Step 6: Verify and Close the Exception

Before closing the exception:

1. Confirm that the corrective action has been completed.
2. Verify the updated inventory information.
3. Confirm the final order status.
4. Record the resolution and responsible team.
5. Update the exception status to Resolved or Closed.

## 7. Escalation Matrix

| Scenario | Responsible Team | Action |
|---|---|---|
| Physical stock discrepancy | Inventory Team | Verify stock and investigate movements. |
| Delayed inventory update | OMS Support Team | Review synchronisation status. |
| Repeated synchronisation failure | Technical Team | Investigate integration issues. |
| Alternative fulfilment required | Fulfilment Manager | Review available fulfilment options. |
| Customer order affected | Customer Support Team | Communicate the approved resolution. |

## 8. Exception Status Definitions

| Status | Meaning |
|---|---|
| Open | Exception has been identified and recorded. |
| Under Investigation | Responsible team is investigating the issue. |
| Resolved | Corrective action has been completed and verified. |
| Escalated | Issue requires intervention from another team. |
| Closed | Exception handling is complete and documented. |

## 9. Key Performance Indicators

The following metrics can be monitored to evaluate exception-handling effectiveness:

- Total inventory mismatch exceptions.
- Average time to resolve an exception.
- Percentage of exceptions resolved without order cancellation.
- Repeat mismatch exceptions by SKU and fulfilment location.
- Inventory synchronisation failure frequency.

## 10. Related Documentation

- Inventory Management User Guide
- Inventory Synchronisation Troubleshooting Guide
- Business Requirements Document
- Functional Requirements Document
- UAT Test Cases

## 11. Disclaimer

This SOP is developed for a fictional portfolio case study using synthetic data. It represents a proposed operational procedure and is not an approved production policy or official HotWax documentation.
