---
title: Reward Allocations CMS Guide
excerpt: Create, edit, archive, and use reward allocations from the CMS.
hidden: false
---
## Overview

This guide shows how to manage [reward allocations](doc:reward-allocations-feature-guide) in the CMS: creating them, finding them, editing them, archiving them, and using them when you credit points or review transactions.

Allocations belong to a single reward item, so you always manage them from that reward item.

***

## Open the Allocations Page

There are two ways in:

1. Go to **Rewards** and open the **Reward Items** tab. In the reward item's row, click the number in the **Allocations** column (for example, *3 allocations*). A reward item with no active allocations shows *No allocations*.
2. In the reward item's row, open the **More** menu (three dots) and choose **Manage Allocations**.

The page shows the reward item's details, with the number of **Active Allocations**, and a table of its allocations.

***

## Find Allocations

* **Tabs.** **Active** and **Archived** switch between the two groups. The page opens on **Active**.
* **Search.** Type part of a name or key into **Search for Allocations** and press Enter. Search matches either field and works inside the selected tab.
* **Table.** Each row shows the allocation's **Name**, **Key**, and **Created** date. Click the copy icon next to a key to copy it, which is handy when you need it for an API request.

General allocation is not listed. It exists on every reward item and cannot be edited.

***

## Create an Allocation

1. On the allocations page, click **Create Allocation**.
2. Enter a **Name**. This is the display name. It is required and can be up to 255 characters.
3. Enter a **Key**, or leave it blank. If you leave it blank, the key is generated from the name (for example, *Gold Tier* becomes `gold-tier`). If that key is already taken on this reward item, a number is added (`gold-tier-2`).
4. Save.

The new allocation is **active** and appears in the **Active** tab.

**Key rules**

* Letters, numbers, hyphens, and underscores only. It must start and end with a letter or number. Maximum 200 characters.
* Entered keys are saved in lowercase.
* Must be unique on this reward item.
* `general_allocation` is reserved.
* **The key cannot be changed later**, because transactions refer to it. Choose it carefully.

If something is wrong, the form shows the message under the field. For example, a duplicate key shows *An allocation with this key already exists for this reward item.*

***

## View or Edit an Allocation

* **View.** Click the row to open it, or choose **View Details** from the row's **More** menu to see the fields without being able to change them. Use **Edit** on that page to start editing.
* **Edit.** Choose **Edit** from the **More** menu. You can change the **Name**. The **Key** is locked.
* **Show ID.** Choose **Show ID** from the **More** menu to see the allocation's id, which the API uses in URLs.

***

## Archive and Activate

Allocations cannot be deleted, because products and transactions may refer to them. Archive an allocation when you no longer need it.

1. Open the **More** menu on the allocation's row and choose **Archive**.
2. Confirm in the **Archive Allocation** dialog.

The allocation moves to the **Archived** tab. While it is archived, points cannot be credited into it and its points cannot be spent. Existing balances and history are kept.

To bring it back, open the **Archived** tab, choose **Activate** from the row's **More** menu, and confirm in the **Activate Allocation** dialog.

***

## Credit Points Into an Allocation

When you credit points in bulk, you can choose where they go.

1. Create a bulk transaction and choose the reward item and the **Credit** type.
2. If the reward item has allocations, a **Reward Allocation** field appears. Pick the allocation the credited points can be spent from.
3. Leave the field on **No allocation** to credit General allocation.

The field is only shown for credits and only when the reward item has allocations.

***

## Review Transactions by Allocation

When you look at a user's reward transactions, open the filter drawer and use **Allocation** to show only the transactions that belong to the allocations you select. **Clear All** resets the selection.

***

## Quick Reference

| I want to... | Where |
| --- | --- |
| See a reward item's allocations | Rewards > Reward Items > click the allocations count, or More > **Manage Allocations** |
| Create an allocation | **Create Allocation** on the allocations page |
| Rename an allocation | More > **Edit** (the key cannot change) |
| Copy a key | Copy icon next to the key |
| Copy an id | More > **Show ID** |
| Stop using an allocation | More > **Archive** |
| Use an archived allocation again | **Archived** tab > More > **Activate** |
| Credit into an allocation | Bulk transaction > **Reward Allocation** |
| Filter transactions | Transactions filter > **Allocation** |

***

## Troubleshooting

| Problem | Cause and fix |
| --- | --- |
| A reward item shows *No allocations* | It has no active allocations. Create one, or check the **Archived** tab. |
| *Key may only contain lowercase letters, numbers, hyphens and underscores...* | The key has a space or another character that is not allowed, or it does not start and end with a letter or number. |
| *An allocation with this key already exists for this reward item.* | Keys are unique per reward item. Pick another key. |
| *is a reserved key and cannot be used* | You entered `general_allocation`. Use a different key. |
| Cannot find the key field to edit | The key is locked after creation. Create a new allocation if you need a different key. |
| The allocation is missing from the credit dropdown | The reward item has no active allocations, or the allocation is archived. |