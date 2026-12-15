---
title: DMA data in data feeds
description: Learn about the upcoming change to Nielsen DMA data in data feeds, and how to keep receiving DMA data if your organization has a license with Nielsen.
feature: Data Feeds
hold: true
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b8734a57-d5fb-44a8-8ee1-65225cecaeae
    internal-label: Data configuration and collection
subfeature_v2:
  - id: ede9f3ba-4ee4-4497-9d8e-e9da5848bda0
    internal-label: Data feeds
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
---
# DMA data in data feeds

Nielsen has updated the licensing terms for its Designated Market Area (DMA) data as it relates to data feeds. Beginning **March 31, 2027**, event-level DMA data in data feeds is populated only if your organization has a licensing agreement directly with Nielsen. This change might affect your business processes.

>[!IMPORTANT]
>
>Changes to existing data pipelines can require planning. Evaluate any downstream dependencies on DMA data and, if needed, complete the licensing process with Nielsen before March 31, 2027 to avoid disruption. See [Keep receiving DMA data in data feeds](#keep-receiving-dma-data).

## What's changing {#changing}

Beginning March 31, 2027, the following data feed columns are populated only for organizations that have a direct licensing agreement with Nielsen:

* `geo_dma`
* `m_geo_dma`

For organizations without a direct licensing agreement, these columns remain in data feeds so that existing feed configurations and schemas continue to work. In newly delivered data feed files, however, these columns contain an empty string (`""`) instead of a DMA value.

## What isn't changing {#not-changing}

* **DMA data in Analysis Workspace, Data Warehouse, and scheduled reports:** DMA data in these tools isn't affected. No additional licensing with Nielsen is required to keep using it.
* **Previously delivered data feed files:** Data feed files delivered before March 31, 2027 aren't changed. DMA values in those files remain intact.
* **Data feeds until March 31, 2027:** Until the change takes effect, data feeds continue to include DMA values as they do today.

## Keep receiving DMA data in data feeds {#keep-receiving-dma-data}

Complete the following steps to determine whether your organization needs DMA data in data feeds and, if it does, to keep receiving it after March 31, 2027.

### Step 1: Determine whether you use DMA data

Review how your organization uses data feeds, and determine whether any downstream processes or queries rely on the `geo_dma` or `m_geo_dma` columns.

* If you rely on DMA data, continue to [Step 2](#obtain-license).
* If you don't need DMA data, make sure that your data feed works correctly when these columns are empty.

### Step 2: Obtain a license from Nielsen {#obtain-license}

To discuss licensing DMA data for your use case, contact your Nielsen representative or email [nielsendma@nielsen.com](mailto:nielsendma@nielsen.com).

Begin this process well before March 31, 2027 to avoid a disruption in service.

### Step 3: Confirm your Nielsen license with Adobe

After your agreement with Nielsen is in place, [contact Customer Care](https://experienceleague.adobe.com/?support-solution=Analytics#support). Adobe can then enable DMA data for your organization.

After DMA data is enabled, the `geo_dma` and `m_geo_dma` columns continue to be populated in newly delivered data feed files.

If you have questions about how this change affects your implementation, contact your Adobe account team.
