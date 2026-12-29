# Inventory Management User Guide

**Project:** Northstar Retail – Omnichannel OMS  
**Document Type:** User Guide  
**Version:** 1.0  
**Status:** Proposed Portfolio Documentation

## 1. Purpose

This guide explains how inventory information is reviewed and managed within a proposed Omnichannel Order Management System (OMS) workflow.

It is intended to help inventory and fulfilment teams understand inventory visibility, stock availability and inventory-related order exceptions.

## 2. Intended Audience

- Inventory Managers
- Warehouse and Fulfilment Teams
- Store Operations Teams
- Customer Support Teams

## 3. Understanding Inventory Information

The OMS uses inventory information to determine whether products are available for customer orders.

Key inventory concepts:

| Term | Description |
|---|---|
| Available Inventory | Stock available for allocation or sale. |
| Reserved Inventory | Stock allocated to an order and held for fulfilment. |
| Inventory at Checkout | Stock quantity reflected when a customer places an order. |
| Inventory at Fulfilment | Stock quantity confirmed at the fulfilment location. |
| Inventory Synchronisation | Process of updating inventory information across connected systems and sales channels. |

## 4. Reviewing Inventory Availability

Follow these general steps when reviewing product availability:

1. Search for the relevant product using its SKU or product identifier.
2. Identify the fulfilment location associated with the order.
3. Review the available inventory quantity.
4. Check whether any stock is already reserved for other orders.
5. Confirm that the displayed inventory information is current.
6. Escalate discrepancies between displayed and physically available stock.

**Note:** Exact screen names and navigation steps depend on the OMS implementation and user permissions.

## 5. Understanding Inventory Reservation

Inventory reservation helps prevent the same stock from being allocated to multiple customer orders.

Proposed workflow:

1. A customer places an order.
2. The OMS validates inventory availability.
3. The system attempts to reserve the required quantity.
4. If reservation succeeds, the order proceeds for confirmation.
5. If reservation fails, the order is handled through the configured exception process.

## 6. Handling Inventory Discrepancies

An inventory discrepancy occurs when the quantity reflected in the system differs from the quantity available at fulfilment.

When a discrepancy is identified:

1. Verify the SKU and order details.
2. Check inventory at the assigned fulfilment location.
3. Review the latest inventory update or synchronisation status.
4. Record the discrepancy.
5. Notify the responsible inventory or fulfilment team.
6. Follow the approved exception-handling process.

## 7. Best Practices

- Review inventory discrepancies regularly.
- Ensure stock movements are recorded accurately.
- Avoid manually adjusting inventory without authorisation.
- Investigate repeated synchronisation delays.
- Escalate unresolved inventory mismatches.
- Maintain accurate records of inventory corrections.

## 8. Troubleshooting Reference

| Issue | Recommended Action |
|---|---|
| Incorrect inventory quantity | Verify physical stock and system records. |
| Delayed inventory update | Check synchronisation status and escalate if required. |
| Stock unavailable during fulfilment | Verify reserved and available quantities. |
| Repeated inventory discrepancies | Investigate stock movement and synchronisation processes. |

## 9. Related Documentation

- Inventory Synchronisation Troubleshooting Guide
- Inventory Mismatch Exception Handling SOP
- Business Requirements Document
- Functional Requirements Document

## 10. Disclaimer

This guide is created for a fictional portfolio case study using synthetic data. It describes proposed OMS workflows and is not an official product manual or a representation of verified production functionality.
