---
title: Bot removal in Adobe Analytics
description: How to remove bots in Adobe Analytics
feature: Bot Removal
role: Admin
exl-id: 6d4b1925-4496-4017-85f8-82bda9e92ff3
TQID: 'https://experienceleague.adobe.com/oAChv7R7BAOTvI4mKpkHsYLyaxhXSxXDWq4R8ma1n-M'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
subfeature_v2:
  - id: b0a1f9d5-5795-42a3-a6d0-bd0e2748fd06
    internal-label: Components
  - id: ef60b66e-5984-4336-ba72-6d978b1b6f87
    internal-label: Report suites
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Bot removal in Adobe Analytics

Adobe Analytics provides multiple options for removing bot traffic from reporting:

## Use Bot Rules

Both standard and custom bot filtering methods are supported in **[!UICONTROL Analytics]** > **[!UICONTROL Admin]** > **[!UICONTROL Report Suites]** > **[!UICONTROL Edit Settings]** > **[!UICONTROL General]** > **[!UICONTROL Bot Rules]**:

| Rule type  | Description  |
|--- |--- |
|Standard IAB bot rules|Selecting **[!UICONTROL Enable IAB Bot Filtering Rules]** uses the [IAB's](https://www.iab.com/) (International Advertising Bureau's) International Spiders & Bots List to remove bot traffic. Most customers select this option at a minimum.|
|Custom bot rules|You can define and add custom bot rules based on user agents, IP addresses, or IP ranges.|

For more detail, see [Understand and configure bot rules](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md).

## Use the Edge Network bot score {#edge-bot-score}

If you send data to Adobe Analytics through the Adobe Experience Platform Edge Network, you can also use [datastream bot detection](https://experienceleague.adobe.com/en/docs/experience-platform/datastreams/bot-detection). Datastream bot detection adds a bot score from `0` through `1` to each event, where `0` means that the event isn't considered bot traffic. Depending on your datastream configuration, the score can include decimal values that reflect how confident the Edge Network is that an event comes from a bot.

Analytics data sent through the Edge Network goes through both systems: datastream bot detection adds the bot score, then Analytics applies your report suite's [bot rules](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md). Analytics bot rules don't use the bot score, so the score doesn't remove any data from reporting on its own. Because Analytics bot rules already remove the hits that they match, the bot score is most useful for traffic that those rules don't catch, such as events flagged by signal-based detection or by datastream bot detection rules. To use the bot score in your reporting:

1. Create a [processing rule](/help/admin/tools/manage-rs/edit-settings/general/processing-rules/pr-overview.md) that copies the context data variable `a.x.botdetection.score` to an eVar. The score arrives as this context data variable because `botDetection.score` isn't one of the [XDM fields that Analytics maps automatically](/help/implement/aep-edge/xdm-var-mapping.md).
1. In the eVar's [settings](/help/admin/tools/manage-rs/edit-settings/conversion-var-admin/conversion-var-admin.md), set **[!UICONTROL Expire After]** to **[!UICONTROL Hit]** so that each score applies only to the event that it came from.
1. [Build a segment](/help/components/segmentation/segmentation-workflow/seg-build.md) that excludes the bot score values that you consider bot traffic. Apply the segment to your Analysis Workspace projects, or use it in a [virtual report suite](/help/components/vrs/vrs-about.md) to remove that traffic from all reporting.

>[!TIP]
>
>eVar values are text, so segments can't compare bot scores numerically. Use text operators instead, such as **[!UICONTROL equals]** `1` or **[!UICONTROL starts with]** `0.9`.

To also report on the name of the bot or rule that matched, map `a.x.botdetection.name` to a second eVar.

## Use a combination of Adobe Tools

In addition, since bots are morphing quickly, Adobe offers several other powerful features that, when combined properly and on a regular basis, can help drive the removal of these enemies of data quality. Those features are: Visitor ID Service, segmentation, Data Warehouse, customer attributes, and virtual report suites. Here is an overview of how you can use these tools.

### Step 1: Pass your visitors' ECID into a new declared ID {#step-1-pass-your-visitors-experience-cloud-id-into-a-new-declared-id}

To start, create a new declared ID in the [People Core Service](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html). Pass your visitor's ECID into this new declared ID, which can be done quickly and easily with [tags in Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html). Let's use the name "ECID" for the declared ID.

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-cust-attr-setup.png)

Here is how this ID can be captured via data element. Be sure to populate your IMS org ID into the data element correctly.

`return Visitor.getInstance("REPLACE_WITH_YOUR_ECORG_ID@AdobeOrg").getExperienceCloudVisitorID();`

Once this data element is set up, follow [these instructions](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html) to pass declared IDs into the ECID Tool using tags in Adobe Experience Platform.

### Step 2: Use segmentation to identify bots

Now that you have your visitor's ECID passed into a declared ID, you can use [segmentation in Analysis Workspace](/help/analyze/analysis-workspace/components/segments/t-freeform-project-segment.md) to identify visitors who are acting like bots. Bots are often defined by their behavior: single access visits, unusual user agents, unknown device/browser information, no referrers, new visitors, unusual landing pages, etc. Use the powers of Workspace drill-downs and segmentation to identify the bots that have evaded IAB filtering and your report suite bot rules. For example, here's a screenshot of a segment that you could use:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg1.png)

### Step 3: Export all [!DNL ECIDs] from the segment via Data Warehouse {#step-3-export-all-experience-cloud-ids-from-the-segment-via-data-warehouse}

Now that you have identified the bots using segments, the next step is to use Data Warehouse to extract all the ECIDs associated with this segment. This screenshot shows how you should set up your [Data Warehouse](/help/export/data-warehouse/data-warehouse.md) request:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-dwh-3.png)

Remember to use [!UICONTROL Experience Cloud Visitor ID] as your dimension and apply the 'Bots' segment.

### Step 4: Pass this list back to Adobe as a Customer attribute

Once the Data Warehouse report arrives, you have a list of ECIDs that must be filtered from historical data. Copy and paste these ECIDs into a blank .CSV file with just two columns, ECID and Bot Flag.

* **ECID**: Make sure that this column header matches the name you gave to the new declared ID above.
* **Bot Flag**: Add 'Bot Flag' as a Customer attribute schema dimension.

Use this .CSV file as your Customer attribute import file, then subscribe your report suite(s) to the Customer attribute as described in this [blog post](https://blog.adobe.com/en/publish/2016/10/20/link-digital-behavior-customers).

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-csv-4.png)

### Step 5: Create a segment that leverages the new Customer attribute

Once your data set has been processed and integrated into Analysis Workspace, create one more segment that leverages your new "Bot Flag" customer attribute dimension and an [!UICONTROL Exclude] container:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg2.png)

### Step 6: Use this segment as your virtual report suite filter

Finally, create a [Virtual report suite](/help/components/vrs/vrs-about.md) that uses this segment to filter out the identified bots:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-vrs.png)

This newly segmented virtual report suite will now result in a cleaner set of data, with the identified bots removed.

### Step 7: Repeat steps 2, 3, and 4 regularly

Set at least a monthly reminder to identify and filter new bots, perhaps before a regularly scheduled analysis.

>[!MORELIKETHIS]
>
>* [Better Bot Blocking (Part 1): The Basics](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-1-the-basics/ba-p/715839)
>* [Better Bot Blocking (Part 2): Identifying Bots and Leveraging CIDR](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-2-identifying-bots-and-leveraging-cidr/ba-p/722132)
>* [Better Bot Blocking (Part 3): The Hit Governor](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-3-the-hit-governor/ba-p/727051)

