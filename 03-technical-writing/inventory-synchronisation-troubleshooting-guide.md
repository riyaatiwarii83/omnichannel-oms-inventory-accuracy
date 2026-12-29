# Inventory Synchronisation Troubleshooting Guide

**Project:** Northstar Retail – Omnichannel OMS  
**Document Type:** Troubleshooting Guide  
**Version:** 1.0  
**Status:** Proposed Portfolio Documentation

## 1. Purpose

This guide helps operational and technical teams identify, investigate and resolve common inventory synchronisation issues in an Omnichannel Order Management System (OMS).

Inventory synchronisation ensures that updated stock information is reflected across the OMS, fulfilment locations and connected sales channels.

## 2. Intended Audience

- Inventory Operations Teams
- Warehouse and Fulfilment Teams
- Customer Support Teams
- OMS Support Teams
- Technical and Integration Teams

## 3. Common Synchronisation Issues

| Issue | Possible Impact |
|---|---|
| Delayed inventory updates | Sales channels may display outdated stock quantities. |
| Failed synchronisation | Inventory changes may not reach connected systems. |
| Incorrect inventory quantities | Orders may be accepted despite insufficient stock. |
| SKU mapping mismatch | Inventory updates may be associated with incorrect products. |
| Location mapping issues | Stock may appear against the wrong fulfilment location. |

## 4. Troubleshooting Procedures

### 4.1 Inventory Update Is Delayed

**Symptoms:**
- Recent stock changes are not visible across sales channels.
- Inventory quantities differ between systems.
- Orders are placed using outdated stock information.

**Steps to investigate:**

1. Identify the affected SKU and fulfilment location.
2. Record the expected inventory quantity.
3. Check the timestamp of the latest inventory update.
4. Review the synchronisation status in the relevant system.
5. Check for pending or failed inventory update events.
6. Escalate persistent delays to the technical support team.

**Expected outcome:**

Inventory information is successfully updated across the connected systems.

### 4.2 Inventory Synchronisation Failed

**Symptoms:**
- Inventory updates are missing.
- Synchronisation events show an error or failure status.
- Stock quantities remain unchanged despite recorded stock movements.

**Steps to investigate:**

1. Identify the failed synchronisation event.
2. Record the relevant SKU, location and event timestamp.
3. Review the available error message or failure reason.
4. Check system connectivity and integration status.
5. Follow the approved retry or recovery procedure.
6. Verify that the updated quantity is reflected after recovery.

**Expected outcome:**

The failed update is successfully processed or escalated for technical resolution.

### 4.3 Incorrect Inventory Quantity

**Symptoms:**
- OMS inventory differs from the fulfilment location's stock records.
- An order is accepted despite insufficient physical stock.
- Inventory discrepancies are repeatedly reported.

**Steps to investigate:**

1. Verify the affected SKU and location.
2. Compare the OMS quantity with the latest available stock record.
3. Review recent stock movements and reservations.
4. Check whether inventory updates were delayed or missed.
5. Record the discrepancy and supporting evidence.
6. Escalate the issue to the inventory management team.

**Expected outcome:**

The discrepancy is investigated and corrected through an authorised process.

### 4.4 SKU or Location Mapping Mismatch

**Symptoms:**
- Inventory updates appear against an incorrect product.
- Stock is associated with an unexpected fulfilment location.
- Inventory quantities do not match the relevant SKU or location.

**Steps to investigate:**

1. Confirm the SKU and location identifiers.
2. Review the relevant product and location mapping records.
3. Identify any incorrect or missing mappings.
4. Escalate mapping corrections to the authorised technical team.
5. Verify the inventory update after correction.

**Expected outcome:**

Inventory information is associated with the correct product and fulfilment location.

## 5. Escalation Guidelines

Escalate an issue when:

- Synchronisation failures continue after the approved recovery process.
- Inventory discrepancies affect multiple SKUs or locations.
- Orders are repeatedly accepted with insufficient inventory.
- The issue cannot be resolved by the operational team.
- A system integration or configuration change is required.

Provide the following information when escalating:

| Information | Details Required |
|---|---|
| SKU ID | Affected product identifier |
| Fulfilment Location | Affected warehouse or store |
| Issue Description | Brief explanation of the problem |
| Timestamp | Time the issue was observed |
| Expected Quantity | Quantity expected in the system |
| Actual Quantity | Quantity currently displayed |
| Error Details | Available error message or event status |
| Order Reference | Relevant order ID, if applicable |

## 6. Preventive Measures

- Monitor inventory synchronisation regularly.
- Investigate recurring delays and failures.
- Maintain accurate SKU and location mappings.
- Review inventory exceptions periodically.
- Ensure stock movements are recorded promptly.
- Maintain clear ownership of unresolved issues.

## 7. Related Documentation

- Inventory Management User Guide
- Inventory Mismatch Exception Handling SOP
- Functional Requirements Document
- Requirements Traceability Matrix

## 8. Disclaimer

This guide is created for a fictional portfolio case study using synthetic data. It describes proposed OMS workflows and generic troubleshooting practices. Exact system screens, error codes and recovery procedures depend on the actual OMS implementation.
