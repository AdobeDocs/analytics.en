---
title: Current Adobe Analytics release notes
description: View the current Adobe Analytics release notes
feature: Release Notes
hold: true
exl-id: 97d16d5c-a8b3-48f3-8acb-96033cc691dc
TQID: 'https://experienceleague.adobe.com/yw30Yij2NBaeuWFqxD4-VH1Hysf8dxOpxHUwsFCYEw8'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: eb9732ab-8232-4b21-bc4c-89de86dbe4d7
    internal-label: Integrations
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
  - id: a421fb65-2c82-457a-921c-28c46b697a39
    internal-label: Analytics basics
subfeature_v2:
  - id: d89ba969-e026-48bf-927e-e9df2f1e34f3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
---
# Current Adobe Analytics release notes (October - December 2026)

**Last update**: December 15, 2026

These release notes cover the October 2026 release period. Adobe Analytics releases operate on a [continuous delivery model](releases.md), which allows for a more scalable, phased approach to feature deployment. Accordingly, these release notes are updated several times a month. Please check them regularly.

## New features or enhancements {#features}

| Feature and description | [Rollout starts](releases.md) | [General Availability](releases.md) |
| ----------- | ---------- | ---- |
| **Read-only permission for the Adobe Analytics MCP server**<br/>Administrators can now give users read-only access to the Adobe Analytics MCP server. The new [!UICONTROL MCP Read-only Access] permission item gives users access to all read-only tools, without letting them create projects, segments, or calculated metrics.<p>The existing [!UICONTROL MCP Access] permission item is renamed to [!UICONTROL MCP Full Access]. Users with this permission keep access to all tools, including tools that create, change, or delete components.</p><p>For more information, see [Set up permissions](https://developer.adobe.com/analytics-mcp/docs/guides/permissions) in the Adobe Analytics MCP server documentation.</p> | | October 6, 2026 |
| **Journey canvas: Compare percentages**<br/>When comparing a journey to a prior period, you can now enable the new [!UICONTROL Compare percentages] option to show the change in percentage points for each node, arrow, and fallout. This is useful when comparing rates, such as retention between nodes or fallout, because the comparison stays accurate even when the number of people in the journey differs between date ranges.<p>For more information, see "Compare percentages" in [Configure a Journey canvas visualization](/help/analyze/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings).</p> | | October 19, 2026 |
| **Concise legend labels in visualizations**<br/>You can now shorten visualization legend labels, allowing you to tell them apart at a glance. The [!UICONTROL Concise labels] setting intelligently focuses on the information that differentiates one label from another by removing metric, segment, dimension item, or date range names that every label shares.<p>Without concise labels, every legend label repeats the shared names, which can result in long labels whose differences are visible only on hover.</p><p>Concise labels are off by default and are available for area, bar, combo, donut, histogram, horizontal bar, line, and Venn visualizations, including stacked versions.</p><p>For more information, see [Concise labels](/help/analyze/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels).</p> | | October 29, 2026 |
| **Automatically generate descriptions for components and projects** <br/>You can now automatically generate descriptions for dimensions, metrics, calculated metrics, segments, and date ranges. This helps Workspace users understand which components to use, especially in organizations with large component libraries. <p>You can generate a description for a single component, or generate descriptions for many components at the same time. For more information, see [Automatically generate descriptions](/help/analyze/analysis-workspace/components/add-component-descriptions.md#automatically-generate-descriptions).</p><p>You can also generate descriptions for Workspace projects when you [save a project](/help/analyze/analysis-workspace/build-workspace-project/save-projects.md) or from [Project info & settings](/help/analyze/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings).</p> | October 29, 2026 | November 18, 2026 |
| **Classification data improvements in Data Warehouse reports**<br/> Classification data is now more accurate in Data Warehouse reports. With these improvements, you might notice the following differences in your Data Warehouse reports:<ul><li>**Blank values where you previously saw classification values**: When a classification value is deleted from a classification set, Data Warehouse now correctly shows a blank. Previously, a deleted classification value could keep appearing in later reports.</li><li>**More complete classification values**: In some cases, Data Warehouse previously showed only one of several different classification values. Data Warehouse now shows each value.</li><li>**Classification values may be represented differently in Analysis Workspace (uncommon)**: Data Warehouse can display all associated classification values, while Analysis Workspace presents a single value. As a result, classification values may occasionally differ between Data Warehouse and Analysis Workspace.</li></ul><p>For more information, see [Classification dimensions in Data Warehouse](/help/export/data-warehouse/component-support.md#classifications).</p> | October 14, 2026 | January 2027 |
| **Improved handling of spaces in Data Warehouse segments**<br/>To align more closely with Analysis Workspace, Data Warehouse now retains spaces in segment values. This includes spaces at the beginning, middle, or end of a value.<p>Previously, Data Warehouse handled spaces as follows:</p><ul><li>Spaces at the beginning and end of a segment value were removed.</li><li>Spaces between words were treated as separators for "contains" operators, so each word was evaluated as a separate value.</li><li>Values that contained only spaces were ignored for "contains" operators.</li></ul><p>As a result of this change, some Data Warehouse reports that use segments might return different results. If your segments use values that include spaces, check that those reports return the results you expect.</p><p>For more information, see [Spaces in segment values](/help/components/segmentation/seg-reference/seg-operators.md#spaces).</p> | | January 4, 2027 |
| **Adobe Brand Visibility integration**<br/>Connect Adobe Brand Visibility with your organization's Adobe Analytics data so you can measure how AI-driven discovery translates into real website engagement and business outcomes.<p>(Documentation link to follow.)</p> | | TBD <br/>(Originally planned for October 2026) |
| **CX Enterprise Coworker: Analyze Adobe Analytics data in Coworker Chat** <br/>Adobe CX Enterprise Coworker Chat can now perform advanced data analysis that was previously possible only in Analysis Workspace. Coworker Chat accesses data from your Adobe Analytics report suites, allowing you to explore that data and get answers to natural-language prompts.<p>For more information, see [Analyze data with Coworker Chat](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-insights/analytics-overview) in the Adobe CX Enterprise Coworker documentation.</p> | October 2, 2026 | October 29, 2026<p>(Originally planned for September 25, 2026)</p> |
| **CX Enterprise Coworker: Root cause analysis for Adobe Analytics data**<br/>Coworker Chat can now investigate why a metric changed in your Adobe Analytics report suites, instead of only reporting that it changed. Ask about a change in a known metric over a known period, such as "Why did revenue spike on Tuesday?", and Coworker Chat surfaces the dimensions and segments that contributed to the change.<p>For more information, see [Business performance overview](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-insights/business-performance/business-performance) in the Adobe CX Enterprise Coworker documentation.</p> | October 13, 2026 | October 29, 2026 |
| **CX Enterprise Coworker: Open visualizations in Analysis Workspace**<br/>When Coworker Chat creates a visualization from your Adobe Analytics data, you can now open it in a new Analysis Workspace project for deeper analysis and more granular control. <p>For more information, see [Open a visualization in Analysis Workspace](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-insights/analytics-chat#open-a-visualization-in-analysis-workspace) in the Adobe CX Enterprise Coworker documentation.</p> | October 13, 2026 | October 29, 2026 |
| **CX Enterprise Coworker: Migrate projects to Customer Journey Analytics**<br/>You can now use Coworker to migrate Adobe Analytics projects and their associated components to Customer Journey Analytics. Coworker validates that the dimensions and metrics in your project are mapped to your Customer Journey Analytics data view, helps you map any that aren't, then re-creates the project in Customer Journey Analytics. Users with the [!UICONTROL Component migration] permission can migrate projects with Coworker, even if they aren't administrators. <p>Previously, you could migrate projects only in the Adobe Analytics user interface or with the Adobe Analytics 2.0 APIs.</p><p>For more information, see [Migrate Adobe Analytics projects to Customer Journey Analytics with Coworker](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-insights/intelligent-implementation-and-administration/migrate-projects-aa-cja) in the Adobe CX Enterprise Coworker documentation.</p> | October 26, 2026 | October 29, 2026 |

### Fixes in Adobe Analytics

<!--This is currently through Dec 11 @3:24pm-->

**Activity Map**: AN-510096, AN-503091, AN-496222, AN-493863, AN-494351
**Analysis Workspace**: AN-512027, AN-506723, AN-509075, AN-509084, AN-506166, AN-503554, AN-504059, AN-504714, AN-503131, AN-503120, AN-497754, AN-496202, AN-496176, AN-499785, AN-492837, AN-493675, AN-514215, AN-514246, AN-514354, AN-468343, AN-454991, AN-468242, AN-467910, AN-510057
**Classifications**: AN-512607, AN-506741, AN-508162, AN-507906, AN-507909, AN-508517, AN-506222, AN-500535, AN-504169, AN-504585, AN-503092, AN-502917, AN-501788, AN-501783, AN-503575, AN-503860, AN-503165, AN-500962, AN-498807, AN-496198, AN-495622, AN-495205, AN-495819, AN-495341, AN-499745, AN-496967, AN-490948, AN-493498, AN-498821, AN-498768, AN-498556, AN-510527, AN-509709, AN-506799, AN-512661, AN-498926, AN-496836, AN-467069, AN-466014, AN-493538, AN-406222, AN-349920, AN-510479, AN-514768, AN-504243, AN-512641, AN-514649, AN-496741, AN-406130
**Data Feeds and Data Warehouse**: AN-518742, AN-512188, AN-509486, AN-506156, AN-507875, AN-508572, AN-503189, AN-504152, AN-504273, AN-494765, AN-511676, AN-514109, AN-510039, AN-517925, AN-514104, AN-514133, AN-435001, AN-438439, AN-441914, AN-512233, AN-504171, AN-502897, AN-503551
**Migration**: AN-504339, AN-505417
**Exports**: AN-505906, AN-502102, AN-497063
**Report Builder**: AN-507040, AN-503623, AN-498671, AN-496203, AN-495591, AN-499565, AN-499494, AN-502100, AN-513348, AN-452887, AN-441864, AN-377504
**Reporting**: AN-497784, AN-502251, AN-498998, AN-493268, AN-494748, AN-451383, AN-519210
**Report suites**: AN-512625, AN-506697, AN-495181, AN-499750, AN-510645, AN-502121, AN-466966
**Scheduled reports**: AN-512029, AN-498635, AN-494373, AN-493900
**Segmentation**: AN-501768, AN-504667, AN-510436, AN-510285, AN-513289, AN-458284, AN-463078
**Other**: AN-511521, AN-508173, AN-508526, AN-510535, AN-504260, AN-502125, AN-501895, AN-504002, AN-498558, AN-497014, AN-495628, AN-499726, AN-499399, AN-510733

### Important notices for Adobe Analytics administrators {#admin}

| Notice | Date added or updated | Description |
| --- | --- | --- |
| **Upcoming change to DMA data in data feeds** | December 15, 2026 | Nielsen has updated the licensing terms for its Designated Market Area (DMA) data as it relates to data feeds. Beginning **March 31, 2027**, the `geo_dma` and `m_geo_dma` columns in data feeds are populated only for organizations that have a licensing agreement directly with Nielsen. For all other organizations, these columns remain in data feeds so that existing feed configurations continue to work, but they contain an empty string (`""`) in newly delivered files.<p>This change doesn't affect DMA data in Analysis Workspace, Data Warehouse, or scheduled reports. Data feed files delivered before March 31, 2027 aren't changed.</p><p>If your organization relies on DMA data in data feeds, begin the Nielsen licensing process well before March 31, 2027 to avoid disruption.</p><p>For more information, including how to have DMA data enabled for your organization after you obtain a Nielsen license, see [DMA data in data feeds](/help/export/analytics-data-feed/c-df-contents/dma-data.md).</p> |

### End-of-life (EOL) notices {#eol}

| EOL Product or Feature | Date added or updated | Description |
| --- | --- | --- |
| **Legacy Report Builder** | June 18, 2025 | The legacy Report Builder add-in was retired in June 2026. All users should begin upgrading their legacy workbooks to the [new Report Builder](/help/analyze/report-builder/rb-overview.md). The new Report Builder is available to both Adobe Analytics and Customer Journey Analytics customers. It has [near feature parity](/help/analyze/report-builder/convert-workbooks.md#unsupported) plus many new convenient features and UI enhancements. To facilitate the upgrade process, the new Report Builder includes an easy workbook conversion feature. The new Report Builder is only available as an add-in through the Microsoft Store. Many organizations require an internal approval process before the add-in can be made available to users. Please allow time for this process and begin working with your organization now to ensure enough time to upgrade your workbooks prior to the EOL date. |
| **Adobe Analytics API (version 1.4)** | July 17, 2024 | On **August 31, 2026**, the following Analytics Legacy API services reached their end of life and were shut down, and any integrations built using these services no longer function:<ul><li>Adobe Analytics API (version 1.4)</li><li>Adobe Analytics WSSE Authentication</li></ul><p>Integrations that use the Adobe Analytics API (version 1.4) must migrate to the [Adobe Analytics 2.0 API](https://developer.adobe.com/analytics-apis/docs/2.0/), while WSSE integrations must migrate to an OAuth-based authentication protocol in the [Adobe Developer Console](https://developer.adobe.com/console).</p><p>See the [Adobe Analytics 1.4 API EOL FAQ](https://developer.adobe.com/analytics-apis/docs/1.4/guides/eol/) for answers to common questions and further guidance.</p> |

## AppMeasurement

For the latest updates on AppMeasurement releases, please refer to [AppMeasurement release notes](https://github.com/adobe/appmeasurement/releases).

## Postponed features

| Feature and description | [Rollout starts](releases.md) | [General Availability](releases.md) |
| -----------|-----------|-----------|
| **Streaming media services: Support schedule data** <br/>You can now upload scheduled data of past live Streaming Media content to more easily and accurately track viewership.<p>The following are examples of live content that are supported with schedule data upload:</p><ul><li>FAST (Free Ad Supported TV) platforms</li><li>Local streams</li><li>Live sports</li></ul><p>Uploading schedule data allows you to track viewership data for individual programs that ran during the time you designate in the upload file. You can even gather viewership data for specific topics or program segments.</p><p>These capabilities are available regardless of how you implemented Streaming Media Collection.</p><p>Previously, it was difficult to accurately tie a given session to specific programs when analyzing live content, and it wasn't possible to tie a given session to individual topics or program segments.</p><p>For more information, see [Upload schedule data to track live content](https://experienceleague.adobe.com/en/docs/media-analytics/using/media-use-cases/track-schedule-data).</p> | October 29, 2025 | TBD<p>(Originally planned for October 29, 2025)</p> |


>[!MORELIKETHIS]
>
>* [Previous release notes for 2026](/help/release-notes/2026.md)
>* [Customer Journey Analytics release notes](https://experienceleague.adobe.com/docs/analytics-platform/using/releases/latest.html)
>* [Streaming media services release notes](https://experienceleague.adobe.com/en/docs/media-analytics/using/release-notes/release-notes)
>* The latest release updates for [Adobe CX Enterprise products](https://business.adobe.com/products/adobe-experience-cloud-products.html)

