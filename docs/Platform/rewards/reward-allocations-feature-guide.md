---
title: Reward Allocations
excerpt: >-
  Split a reward item's points into named pools that can be spent only where you
  choose. Manage them in the CMS or with the API.
hidden: true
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

1. Create a bulk transaction and choose the reward item and the **Credit** type.
2. If the reward item has active allocations, a **Reward Allocation** field appears. Pick the allocation the credited points can be spent from.
3. Leave it on **No allocation** to credit General allocation.

The field appears only for credits, and only lists active allocations.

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
| Credit into an allocation | Bulk transaction > **Reward Allocation** |
| Filter transactions | Transactions filter > **Allocation** |

***

## Manage Allocations With the API

All endpoints are under `/api/v1/` and use JSON. Allocations are addressed by their id (uuid), and an unknown reward item returns `404`.

```
/api/v1/reward-items/{reward_item_id}/allocations/
```

| Action | Request | Notes |
| --- | --- | --- |
| List | `GET /` | Filter with `status`. Ordered by key. Paginated. General allocation is not listed. |
| Create | `POST /` | Body: `key` and `name`. Returns `201`. |
| Retrieve | `GET /{allocation_id}/` | `404` if the allocation belongs to a different reward item |
| Update | `PATCH` or `PUT /{allocation_id}/` | Only `name` can change |
| Archive | `POST /{allocation_id}/archive/` | No body. Returns `400` if the allocation is not active. |
| Unarchive | `POST /{allocation_id}/unarchive/` | No body. Returns `400` if the allocation is not archived. |
| Delete | `DELETE` | Not supported. Returns `405`. Archive instead. |

### Authentication

| Method | Requirement |
| --- | --- |
| `GET` | Any valid token |
| `POST`, `PUT`, `PATCH` | Producer access token (`Authorization: Bearer <token>`) |

Unauthenticated writes return `401` or `403`.

### The allocation object

```json
{
  "id": "6f1c6c4e-8f0b-4a53-9a43-0b1e6f3d2a11",
  "key": "gold-tier",
  "name": "Gold Tier",
  "status": "active"
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `id` | uuid | Read-only. Used in URLs. |
| `key` | string | Required on create. Immutable. Max 200 characters. |
| `name` | string | Required. Max 255 characters. |
| `status` | string | Read-only: `active` or `archived`. Any value you send is ignored. |

### List allocations

```
GET /api/v1/reward-items/{reward_item_id}/allocations/?status=active
```

| Query parameter | Description |
| --- | --- |
| `status` | `active` or `archived` |
| `page`, `page_size` | Pagination |

```json
{
  "count": 2,
  "next": null,
  "previous": null,
  "results": [
    { "id": "...", "key": "gold-tier", "name": "Gold Tier", "status": "active" },
    { "id": "...", "key": "summer", "name": "Summer", "status": "archived" }
  ]
}
```

### Create an allocation

```bash
curl -X POST "$HOST/api/v1/reward-items/$REWARD_ITEM_ID/allocations/" \
  -H "Authorization: Bearer $PRODUCER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"key": "Gold-Tier", "name": "Gold Tier"}'
```

Returns `201 Created`. The key is stored lowercased (`gold-tier`) and `status` is `active`, even if you sent a status.

A `400` is returned for an invalid key format, the reserved key `general_allocation`, or a key that already exists on this reward item.

### Update an allocation

Only `name` can change. Sending a different `key` returns `400` (`Allocation key cannot be changed.`). Re-sending the same key is accepted, and `status` is ignored.

```bash
curl -X PATCH "$HOST/api/v1/reward-items/$REWARD_ITEM_ID/allocations/$ALLOCATION_ID/" \
  -H "Authorization: Bearer $PRODUCER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Gold Tier Members"}'
```

### Archive and unarchive

```
POST /api/v1/reward-items/{reward_item_id}/allocations/{allocation_id}/archive/
POST /api/v1/reward-items/{reward_item_id}/allocations/{allocation_id}/unarchive/
```

Both return the updated allocation (`200`). Archiving a non-active allocation, or unarchiving a non-archived one, returns `400` with `{"detail": "..."}`.

### Errors

Validation errors are keyed by field:

```json
{ "key": ["'general_allocation' is a reserved key and cannot be used."] }
```

Credit and debit errors nest the message under `detail`:

```json
{ "allocation_keys": { "detail": "Allocation 'foo' doesn't exist for this reward item" } }
```

| Status | Cause |
| --- | --- |
| `400` | Invalid key, reserved key, duplicate key, changed key, or an invalid status change |
| `401` / `403` | Missing token, or the token is not a producer token for a write |
| `404` | Unknown reward item or allocation |
| `405` | `DELETE` is not supported |

***

## Crediting Into an Allocation

The credit endpoint (`POST /api/v1/profiles/{profile_id}/reward-item-credits/`) accepts an optional `allocation_key`. The allocation must exist on the reward item and be active, otherwise the request fails with a `400` under `allocation_key`. Leave it out, or send `null`, to credit General allocation.

```json
{
  "reward_item_id": "<reward item id>",
  "reward_item_amount": 100,
  "allocation_key": "gold-tier",
  "expires_at": "2027-03-31"
}
```

***

## Debiting From Allocations

The debit endpoint (`POST /api/v1/profiles/{profile_id}/reward-item-debits/`) accepts two optional fields that decide which points can be spent.

| Field | Type | Behaviour |
| --- | --- | --- |
| `allocation_keys` | list of strings | Allocations to spend, drained in the order given. Keys are case-sensitive. Allocations that are not listed are never touched. |
| `include_general_allocation` | boolean | Whether General allocation may be spent after the listed allocations. Defaults to `true` when `allocation_keys` is empty, and `false` otherwise. |

**Rules**

* Within an allocation, and within General allocation, points with the soonest expiry are spent first. Points that never expire are spent last.
* Archived allocations are skipped.
* If the points you allow cannot cover the amount, nothing is written and the request fails with a `400`.
* `include_general_allocation: false` with no `allocation_keys` is rejected.
* Duplicate keys, or keys that do not exist on the reward item, are rejected under `allocation_keys`.

The response shows where the points came from, in the order they were drawn. The amounts always add up to the debit.

```json
{
  "id": "<transaction id>",
  "new_balance": 40,
  "allocation_splits": [
    { "allocation_key": "gold-tier", "amount": 60 },
    { "allocation_key": "general_allocation", "amount": 10 }
  ]
}
```

***

## Balances and Transactions

### Balance per allocation

```
GET /api/v1/profiles/{profile_id}/reward-item-balances/{reward_item_id}/allocation-balances/
```

The token must belong to the profile itself. General allocation is always first, and archived allocations are included with their status.

| Query parameter | Description |
| --- | --- |
| `allocation_id` | Allocation id (`400` if invalid) |
| `allocation_key` | One or more keys. Repeat the parameter or separate with commas. Use `general_allocation` for General allocation. |
| `allocation_name` | One or more names, matched case-insensitively |
| `allocation_status` | `active` or `archived` |
| `page`, `page_size` | Pagination (default 20, maximum 1000) |

Different filters combine with AND. Several values of one filter combine with OR.

```json
{
  "count": 2,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": null,
      "allocation_key": "general_allocation",
      "allocation_name": "General allocation",
      "allocation_status": "active",
      "balance": 25
    },
    {
      "id": "6f1c6c4e-8f0b-4a53-9a43-0b1e6f3d2a11",
      "allocation_key": "gold-tier",
      "allocation_name": "Gold Tier",
      "allocation_status": "active",
      "balance": 40
    }
  ]
}
```

### Transactions by allocation

`GET /api/v1/reward-transactions/` accepts `allocation_key` (also `allocation_keys`, comma separated) and `allocation_id` to list only the transactions of those allocations.

***

## Products

Reward Store products can be tied to an allocation, so they can only be paid for with that pool.

| Field | Direction | Description |
| --- | --- | --- |
| `reward_item_allocation` | read | The allocation the product is pinned to |
| `reward_item_allocation_id` | write | Allocation id, or `null` to clear |
| `use_general_allocation_points` | read and write | Whether General allocation points may also pay for the product |

***

## Constraints

* The key cannot be changed after creation, and `general_allocation` cannot be used as a key.
* Allocations cannot be deleted, only archived.
* A key only has to be unique within its reward item.
* Credits can only go into active allocations.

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