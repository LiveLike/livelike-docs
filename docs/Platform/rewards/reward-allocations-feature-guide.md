---
title: Reward Allocations
excerpt: >-
  Split a reward item's points into named pools that can be spent only where you
  choose. Manage them in the CMS or with the API.
hidden: false
---
## Overview

A **reward allocation** is a named pool of points inside a reward item, for example `gold-tier` or `summer-campaign`. Points credited into an allocation can only be spent where that allocation is allowed. Points that belong to no allocation sit in **General allocation** (key `general_allocation`), which every reward item has automatically.

**What you can do**

- **Create pools of points** per reward item, each with a name and a unique key.
- **Credit into a pool.** Add an `allocation_key` when you credit points, so those points belong to that pool.
- **Control where points are spent.** Debits name the allocations they may draw from, in order.
- **See balances per pool.** Read a user's balance for every allocation of a reward item.
- **Archive pools you no longer use** without losing the history attached to them.

You can manage allocations in the **CMS** or with the **API**. Both follow the same rules, so the same invalid input gives the same error message in either.

***

## Why Use Allocations

Without allocations, every point a user holds is interchangeable. Allocations let one reward item carry several kinds of points without creating a separate reward item for each.

| Goal | How allocations help |
| --- | --- |
| **Run a campaign budget** | Credit campaign points into a `summer-campaign` allocation and let them be spent only on campaign products |
| **Reward a tier** | Credit tier points into `gold-tier` and keep them apart from everyday points |
| **Keep promotional points separate** | Spend promotional points first, or only on selected products, and leave general points untouched |
| **Report by pool** | Filter transactions and balances by allocation to see how each pool is used |

***

## Key Concepts

### General allocation

Points that are not credited into a named allocation belong to **General allocation**. It always exists, you do not create or edit it, and its key is reserved: `general_allocation`.

### Key

The key is how an allocation is referenced in credits, debits, balances, and transaction filters.

* Unique per reward item.
* Stored in lowercase.
* Letters, numbers, hyphens, and underscores. It must start and end with a letter or number. Maximum 200 characters (`^[a-z0-9]+(?:[-_][a-z0-9]+)*$`).
* Cannot be changed after the allocation is created, because transactions refer to it.
* `general_allocation` is reserved and cannot be used.

### Status

An allocation is either **active** or **archived**.

* New allocations are **active**.
* Status changes only through the archive and unarchive actions. It cannot be set when creating or updating an allocation.
* Allocations cannot be deleted, because products and transactions may refer to them. Archive instead.
* You cannot credit into an archived allocation, and its points cannot be spent. Archived allocations still appear in balances with the status `archived`.

***

## How It Works

1. **Create** an allocation on a reward item.
2. **Credit** points into it, by sending `allocation_key` on the credit request or by choosing the allocation in the CMS bulk credit.
3. **Spend** points with a debit. List the allocations the debit may draw from, and whether General allocation may be used after them.
4. **Check balances** per allocation at any time.
5. **Archive** the allocation when the campaign or tier ends.

***

## Manage Allocations in the CMS

Allocations belong to a single reward item, so you always manage them from that reward item.

### Open the allocations page

1. Go to **Rewards** and open the **Reward Items** tab.
2. In the reward item's row, click the number in the **Allocations** column (for example, *3 allocations*), or open the **More** menu and choose **Manage Allocations**. A reward item with no active allocations shows *No allocations*.

The page shows the reward item's details, with the number of **Active Allocations**, and a table of its allocations.

### Find allocations

* **Tabs.** **Active** and **Archived** switch between the two groups. The page opens on **Active**.
* **Search.** Type part of a name or key into **Search for Allocations** and press Enter. Search matches either field and works inside the selected tab.
* **Table.** Each row shows the **Name**, **Key**, and **Created** date. Click the copy icon next to a key to copy it, which is handy for API requests.

General allocation is not listed.

### Create an allocation

1. Click **Create Allocation**.
2. Enter a **Name**. This is the display name. It is required and can be up to 255 characters.
3. Enter a **Key**, or leave it blank. If you leave it blank, the key is generated from the name (for example, *Gold Tier* becomes `gold-tier`). If that key is already taken on this reward item, a number is added (`gold-tier-2`).
4. Save.

The new allocation is **active** and appears in the **Active** tab. If something is wrong, the form shows the message under the field. **The key cannot be changed later**, so choose it carefully.

### View or edit an allocation

* **View.** Click the row, or choose **View Details** from the row's **More** menu, to see the fields read-only. Use **Edit** on that page to start editing.
* **Edit.** Choose **Edit** from the **More** menu. You can change the **Name**. The **Key** is locked.
* **Show ID.** Choose **Show ID** from the **More** menu to see the allocation id, which the API uses in URLs.

### Archive and activate

1. Open the **More** menu on the allocation's row and choose **Archive**.
2. Confirm in the **Archive Allocation** dialog.

The allocation moves to the **Archived** tab. Credits into it and spending from it stop, and existing balances and history are kept. To bring it back, open the **Archived** tab, choose **Activate** from the row's **More** menu, and confirm.

### Credit points into an allocation

Credit a single user from their **Reward Transactions** section:

1. Go to **User Profiles** and open the user.
2. Open the **Reward Transactions** tab and click **Add Transaction**.
3. Choose the reward item and the **Credit** type.
4. If the reward item has active allocations, a **Reward Allocation** field appears. Pick the allocation the credited points can be spent from.
5. Leave it on **No allocation** to credit General allocation, then save.

The field appears only for credits, and only lists active allocations. To credit many users at once, use **Bulk Transaction** under **Rewards**, which has the same **Reward Allocation** field.

### Review transactions by allocation

In a user's reward transactions, open the filter drawer and use **Allocation** to show only the transactions of the allocations you select. **Clear All** resets the selection.

### CMS quick reference

| I want to... | Where |
| --- | --- |
| See a reward item's allocations | Rewards > Reward Items > click the allocations count, or More > **Manage Allocations** |
| Create an allocation | **Create Allocation** on the allocations page |
| Rename an allocation | More > **Edit** (the key cannot change) |
| Copy a key or an id | Copy icon next to the key, or More > **Show ID** |
| Stop using an allocation | More > **Archive** |
| Use an archived allocation again | **Archived** tab > More > **Activate** |
| Credit into an allocation | User > **Reward Transactions** > **Add Transaction** > **Reward Allocation** |
| Filter transactions | Transactions filter > **Allocation** |

<br />

***

## Troubleshooting

| Problem | Cause and fix |
| --- | --- |
| A reward item shows *No allocations* | It has no active allocations. Create one, or check the **Archived** tab. |
| *Key may only contain lowercase letters, numbers, hyphens and underscores...* | The key has a space or another character that is not allowed, or it does not start and end with a letter or number. |
| *An allocation with this key already exists for this reward item.* | Keys are unique per reward item. Pick another key. |
| *is a reserved key and cannot be used* | You entered `general_allocation`. Use a different key. |
| *Allocation key cannot be changed.* | The key is locked after creation. Create a new allocation if you need a different key. |
| The allocation is missing from the CMS credit dropdown | The reward item has no active allocations, or the allocation is archived. |