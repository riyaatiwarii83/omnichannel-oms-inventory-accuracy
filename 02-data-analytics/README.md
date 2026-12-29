# Data Analytics – Omnichannel OMS Inventory Accuracy

## 1. Overview

This section documents the data analysis conducted for the Northstar Retail Omnichannel OMS case study.

The analysis uses a synthetic dataset containing 12,000 retail orders across multiple sales channels and fulfilment locations over a 90-day period.

The objective is to examine order cancellations, inventory discrepancies, stock shortfalls and inventory synchronisation delays to identify patterns that may help improve inventory accuracy and order fulfilment.

## 2. Dataset Overview

| Attribute | Description |
|---|---|
| Dataset | Synthetic Omnichannel Retail Orders |
| Total Records | 12,000 |
| Analysis Period | 1 September – 29 November 2026 |
| Sales Channels | Website, Mobile App, Physical Store |
| Fulfilment Locations | 5 |
| Primary Analysis Area | Inventory mismatch cancellations |

## 3. Analysis Objectives

- Establish baseline order and cancellation metrics.
- Analyse cancellation patterns across sales channels.
- Compare cancellation and inventory mismatch patterns across fulfilment locations.
- Investigate the relationship between inventory synchronisation delays and cancellations.
- Quantify stock shortfalls associated with inventory mismatch cancellations.
- Identify areas requiring further business and technical investigation.

## 4. Analysis Artefacts

The following analytical documents will be maintained in this section:

| Document | Purpose |
|---|---|
| Dataset Overview and Data Quality | Describe the dataset structure and quality checks |
| KPI Analysis | Establish baseline business performance |
| Channel and Location Analysis | Compare operational patterns across channels and locations |
| Inventory Discrepancy Analysis | Examine inventory differences and stock shortfalls |
| Synchronisation Delay Analysis | Investigate cancellation patterns across delay categories |
| Business Insights and Recommendations | Translate findings into actionable recommendations |

## 5. Key Baseline Findings

| Metric | Finding |
|---|---:|
| Total Orders | 12,000 |
| Cancelled Orders | 960 |
| Overall Cancellation Rate | 8% |
| Inventory Mismatch Cancellations | 336 |
| Mismatch Share of Cancellations | 35% |
| Total Calculated Stock Shortfall | 425 units |
| Average Stock Shortfall per Mismatch Cancellation | 1.26 units |

## 6. Analytical Approach

The analysis uses spreadsheet-based data preparation, formula-driven calculations, aggregation and comparative analysis.

The investigation focuses on identifying patterns rather than assuming causation. Observed associations between synchronisation delays and cancellation outcomes require further validation through stakeholder interviews, system logs and operational process reviews.

## 7. Important Limitations

- The dataset is entirely synthetic and does not contain actual company or customer data.
- Findings represent the constructed case study, not the performance of a real retailer.
- The analysis identifies associations and patterns, not proven root causes.
- Recommendations are proposed and have not been implemented or validated in a live OMS.

## 8. Project Status

**Status:** Analytical baseline established; detailed analysis and business interpretation in progress.
