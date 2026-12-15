---
title: Classification Sets Rules
description: Learn how to use classification sets rules to define rules for classification data.
feature: Classifications
exl-id: 604dbd2e-decd-4b18-b170-94337e6cc71a
TQID: 'https://experienceleague.adobe.com/GWzXfm7S6KD4k6CG-yElJesnQzhfCAcCwNZII0zQ1HM'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b8734a57-d5fb-44a8-8ee1-65225cecaeae
    internal-label: Data configuration and collection
  - id: 00071d55-23eb-5795-a8d9-9d9b784f2791
    internal-label: Classifications
subfeature_v2:
  - id: c89b8d67-4154-4bfd-87fa-95e9c48afc6a
    internal-label: Data classifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
---
# Classification sets rules

You use rules to support automatic classifications in scenarios where your key dimension is constantly changing. The update of classifications through [upload](/help/components/classifications/sets/manage/schema.md#upload) or [automation](/help/components/classifications/sets/manage/schema.md#automate) becomes a cumbersome process or lacks proper classification for new dimension values. For example, internal campaigns, tracking codes, or product SKUs. 

The dimension must contain values that allow you to apply one or more rules so you can derive classification data from the dimension values.

You define rules within the context of a classification set. This context implies that rules are applied (when activated) to all report suite and key dimension combinations that are subscribed to the classification set. This implementation is different from how the legacy Classification rule builder works. In the Classification rule builder, you define one or more rules as part of a rule set separately, and then associate the rule set with one or more report suites. In the new interface, the rules within the classification set are also referred to as rule set. However, the rule sets are defined within the same interface where you configure other classification set attributes.

>[!IMPORTANT]
>
>The different context that the new rule builder uses implies that sub-classifications are evaluated against the value of the immediate parent classification column, and not against the original root dimension value.



To define a rule set for a classification set:

1. Select **[!UICONTROL Components]** from the Adobe Analytics top menu bar, then select **[!UICONTROL Classification sets]**.
1. In **[!UICONTROL Classification Sets]**, select the **[!UICONTROL Classification Sets]** tab.
1. In the **[!UICONTROL Classifications Sets]** manager, select the classification set for which you want to define the rules.
1. In the **[!UICONTROL Classification Set: _classification set name_]** dialog, select the **[!UICONTROL Rules]** tab. 

   * If accessing the **[!UICONTROL Rules]** interface for the first time, or if using the legacy builder, a dialog appears to help you get started. The options are:

     * **Migrate existing rules**. Import your current classification rules and continue to work with these rules in the new interface. Your existing rules are preserved and converted to the new format. 
       * Select **[!UICONTROL Migrate rules]** to continue.
       * In the **[!UICONTROL Confirm migration]** dialog, read the implications of the migration.
         * Select **[!UICONTROL Migrate rules]** to confirm the migration. After the migration is completed, use the [Rule set interface](#rule-set-interface) to create new rules and edit your existing migrated rules.
         * Select **[!UICONTROL Cancel]** to cancel the migration
       
     * **Start fresh**. Create new classification rules from scratch using the new rule builder. Select this option if you want to redesign your classification logic or start fresh with new classification rules. 
       * Select **[!UICONTROL Create new rules]** to continue.
       * In the **[!UICONTROL Confirm start fresh]** dialog, read the implications of a fresh start.
         * Select **[!UICONTROL Start fresh]** to confirm a fresh start and discard any existing rules. Use the [Rule set interface](#rule-set-interface) to create new rules.
         * Select **[!UICONTROL Cancel]** to cancel.


     * **Use legacy interface**. Continue to use the previous rule builder interface. You can migrate to the new experience at any time when you're ready. 
       * Select **[!UICONTROL Go to legacy interface]** to continue. You are directed to the legacy **[!UICONTROL Classification Rule Builder]** interface.

   * If you already have migrated rules or created new rules for a classification set, you end up directly in the Rule set interface. 



## Rule set interface {#rule-set-interface}

>[!CONTEXTUALHELP]
>id="classificationsets_rules_samplekeys"
>title="Sample keys"
>abstract="Type or paste test keys to test the ruleset. Each line is a separate key value. Select **[!UICONTROL Test Ruleset]** to show a dialog with the results."


To create or edit rules, use the Rule set interface.

![Rule set interface](assets/rulesets-ui.png)

| | Name | Description |
|---|---|---|
| 1 | **[!UICONTROL Functions]** | You use the **[!UICONTROL Functions]** area to select and drag and drop your functions to the rule set builder. |
| 2 | **Rule set builder** | You build your rule set using one or more rules. A rule is the implementation of a function and always associated with only one function. A function can have multiple operators. You create a rule by dragging and dropping a function into the rule set builder. The function type defines the interface of the rule. <br/>See the [Rule interface](#rule-interface) for more information.<br/>You can insert functions at any place, and the functions are executed in sequence to determine the final values for the classifications.<br/>Use **[!UICONTROL Collapse all]** to collapse all rules and use **[!UICONTROL Expand all]** to expand all rules. |
| 3 | **[!UICONTROL Status]** | Show the status and last modified date of the rule set. <br/>Select **[!UICONTROL Activate]** to activate the rule set. <br/>Select **[!UICONTROL Deactivate]** to deactivate the rule set. |
| 4 | **[!UICONTROL Overwrite Values]** | Select how to overwrite values. <ul><li>**[!UICONTROL Overwrite any existing values]**. Overwrites a value that already exists in the classification data.</li><li>**[!UICONTROL Overwrite only unset values]**. Overwrites only a value that is not set (unset).</li></ul>Example:<table><thead><tr><th scope="col">Setting</th><th scope="col">Existing data</th><th scope="col">Rule result</th><th scope="col">Outcome</th></tr></thead><tbody><tr><td>Overwrite any existing values</td><td>Partner</td><td>Email</td><td>**Email**</td></tr><tr><td>Overwrite only unset values</td><td>Partner</td><td>Email</td><td>**Partner**</td></tr><tr><td>Overwrite only unset values</td><td>*Unset*</td><td>Email</td><td>**Email**</td></tr></tbody></table> | 
| 5 | **[!UICONTROL Lookback]** | Specify the lookback window for the rule set.<br/>Select an option (from 1 month to 6 months) from the drop-down menu.<br/>Select **[!UICONTROL Perform lookback]** to perform a lookback using the selected lookback period. |
| 6 | **[!UICONTROL Test options]** | Use sample key dimension values to test the classifications: <ul><li>Add or paste values in the **[!UICONTROL Sample keys]** text area.<br/>Check **[!UICONTROL Remember sample keys]** to ensure that sample keys persist across different usage of the rule set interface.</li><li>Select **[!UICONTROL Test rule set]** to test your rule set.</li></ul> |


## Rule interface

You define each individual rule within the rule set in the Rule interface. The interface consists of the following elements:

![Rule interface](assets/rule-ui.png)

| | Description |
|---|---|
| 1 | The name of the selected function and the input entered for the function. |
| 2 | The input for the selected function. The input depends on the selected function. For example, for the **[!UICONTROL Regular expression]** function, the input is a regular expression. And for the **[!UICONTROL Split]** function, the input is a token. Enter the appropriate input for the specific function. For example, `^(.+)\:(.+)\:(.+)$` for a regular expression that identifies three classifications in an internal campaign code. |
| 3 | Each operation sets a specific classification to a value. <br/>Select a classification from the **[!UICONTROL Set Classification]** drop-down menu and enter a value for **[!UICONTROL to]**. <br/>Use ![CrossSize400](/help/assets/icons/CrossSize400.svg) to delete an operation from the list. |
| 4 | Select ![Add](/help/assets/icons/Add.svg) **[!UICONTROL Add operation]** to add an additional operation to the function. |
| 5 | Select ![ChevronDown](/help/assets/icons2/ChevronDown.svg) to collapse the rule. Select ![ChevronLeft](/help/assets/icons/ChevronLeft.svg) to expand the rule.<br/>Select ![CrossSize400](/help/assets/icons/CrossSize400.svg) to delete the rule. |

## Function reference 

For each supported function, find details below on required input and sample use cases.


### Starts With…

Sets a classification based on a specific value that the key dimension starts with. 

+++ Details 

#### Required input

Enter a value for **[!UICONTROL Starts With]**. For example: `em`.

#### Use case

You want to define a rule to assign `Email` as the value for the **[!UICONTROL Channel]** classification when the value for key dimension Internal Campaign starts with `em` (for example: `em:FY2025:Summer Sale`).

>[!BEGINTABS]

>[!TAB Rule]

![Rule - Starts With](assets/rule-startswith.png)

>[!TAB Test results]

![Rule - Starts With Test Results](assets/rule-startswith-test.png)

>[!ENDTABS]

+++



### Ends With…

Sets a classification based on a specific value that the key dimension ends with. 

+++ Details 

#### Required input

Enter a value for **[!UICONTROL Ends With]**. For example: `2025`.

#### Use case

You want to define a rule to assign `2025` as the value to the **[!UICONTROL Year]** classification when the value for key dimension Internal Campaign contains `2025` (for example: `em:Summer Sale:FY2025`).

>[!BEGINTABS]

>[!TAB Rule]

![Rule - Ends With](assets/rule-endswith.png)

>[!TAB Test results]

![Rule - Ends With Test Results](assets/rule-endswith-test.png)

>[!ENDTABS]

+++


### Contains…

Sets a classification based on a specific value that the key dimension contains. 

+++ Details 

#### Required input

Enter a value for **[!UICONTROL Contains]**. For example: `Winter`.

#### Use case

You want to define a rule to assign `Winter Sale` as a value to the **[!UICONTROL Type]** classification when the value for key dimension Internal Campaign contains `Winter` (for example: `fb:Winter:FY2024`).


>[!BEGINTABS]

>[!TAB Rule]

![Rule - Contains](assets/rule-contains.png)

>[!TAB Test results]

![Rule - Contains Results](assets/rule-contains-test.png)

>[!ENDTABS]

+++


### Matches

Sets a classification based on a specific value that matches with the key dimension value. 

+++ Details 

#### Required input

Enter a value for **[!UICONTROL Matches]**. For example: `em:Summer:2025`.

#### Use case

You want to define a rule to assign `Email` as a value to the **[!UICONTROL Channel]** classification, `Summer Sale` as a value to the **[!UICONTROL Type]** classification, and `2025` to the **[!UICONTROL Year]** classification. But only when the value for key dimension Internal Campaign matches `em:Summer:2025`.


>[!BEGINTABS]

>[!TAB Rule]

![Rule - Matches](assets/rule-matches.png)

>[!TAB Test results]

![Rule - Matches](assets/rule-matches-test.png)

>[!ENDTABS]

+++


### Regular expression

Sets one or more classifications based on a regular expression applied to the key dimension value. 

+++ Details 

#### Required input

Enter a value for **[!UICONTROL Regular Expression]**. For example: `^(.+)\:(.+)\:FY(.+)$`.

#### Use case

Define a rule to assign values to the **[!UICONTROL Channel]**, **[!UICONTROL Type]**, and **[!UICONTROL Year]** classifications by applying the regular expression `^(.+)\:(.+)\:FY(.+)$` and using match groups (`$1`, `$2`, and `$3`) to the Internal Campaign key dimension.

>[!BEGINTABS]

>[!TAB Rule]

![Rule - Regular expression](assets/rule-regex.png)

>[!TAB Test results]

![Rule - Regular expression Test results](assets/rule-regex-test.png)

>[!ENDTABS]



#### Reference Table

See below for a reference table of regular expressions.

| Regular expression | Description |
|---|---|
|  `(?ms)`  | Match the entire regular expression against a multi-line input, allowing the `.` wildcard to match any newline characters  |
|  `(?i)`  | Match the entire regular expression to be case insensitive  |
|  `[abc]`  | A single character of: a, b or c  |
|  `[^abc]`  | Any single character except: a, b, or c  |
|  `[a-z]`  | Any single character in the range a-z  |
|  `[a-zA-Z]`  | Any single character in the range a-z or A-Z  |
|  `^`  | Start of line (matches the beginning of the line)  |
|  `$`  | Match the end of the line (or before the newline at the end)  |
|  `\A`  | Start of string  |
|  `\z`  | End of string  |
|  `.`  | Match any character (except a new line)  |
|  `\s`  | Any whitespace character  |
|  `\S`  | Any non-whitespace character  |
|  `\d`  | Any digit  |
|  `\D`  | Any non-digit  |
|  `\w`  | Any word character (letter, number, underscore)  |
|  `\W`  | Any non-word character  |
|  `\b`  | Any word boundary  |
|  `(...)`  | Capture everything enclosed  |
|  `(a\b)`  | a or b  |
|  `a?`  | Zero or one of a  |
|  `a*`  | Zero or more of a  |
|  `a+`  | One or more of a  |
|  `a{3}`  | Exactly 3 of a  |
|  `a{3,}`  | 3 or more of a  |
|  `a{3,6}`  | Between 3 and 6 of a  |

+++


### Split

Splits the key dimension value, based on a token, to one or more classifications.

+++ Details

#### Required input

Enter a value for **[!UICONTROL Split]**. For example: `:`.

#### Use case

You want to define a rule that splits the values for key dimension Internal Campaign to the **[!UICONTROL Channel]**, **[!UICONTROL Type]**, and **[!UICONTROL Year]** classifications based on the `:` **[!UICONTROL Token]**.

>[!BEGINTABS]

>[!TAB Rule]

![Rule - Split](assets/rule-split.png)

>[!TAB Test results]

![Rule - Split Test results](assets/rule-split-test.png)

>[!ENDTABS]

+++

## Rule priority

The last rule determines the value for the classification if:

* A key dimension value is matched to multiple rules. 
* The rules set contain rules with the same **[!UICONTROL Set Classification]** operation. 
 
Rank the most important **[!UICONTROL Set Classification]** operation as part of the last rule in your rule set.

If you create multiple rules that do not share the same **[!UICONTROL Set Classification]** operation, processing order does not matter.


### Example

You want to classify with the classification **[!UICONTROL Type]** what type of search users perform using the search string as the key dimension. For example, using this rule set:

![Rules priority](assets/rule-priority.png)

* When a user searches for `Cowboys with Tony Romo`, `Team` is classified as **[!UICONTROL Type]**. 
* When a user searches for `Cowboys vs. Broncos with Tony Romeo`, `Player` is classified as **[!UICONTROL Type]**.
* When a user searches for `Cowboys vs. Broncos`, `Team` is classified as **[!UICONTROL Type]**.
