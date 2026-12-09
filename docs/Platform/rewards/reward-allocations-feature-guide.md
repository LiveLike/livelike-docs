---
title: Reward Allocations
excerpt: >-
  Split a reward item's points into named pools that can be spent only on the
  products you choose.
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

Allocations can be managed in the CMS (see the [Reward Allocations CMS Guide](doc:reward-allocations-cms-guide)) or through the API (see the Reward Allocations section of the Rewards API reference).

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

Points that are not credited into a named allocation belong to **General allocation**. It always exists, it is not created or edited by you, and its key is reserved: `general_allocation`.

### Key

The key is how an allocation is referenced in credits, debits, balances, and transaction filters.

* Unique per reward item.
* Stored in lowercase.
* Letters, numbers, hyphens, and underscores. It must start and end with a letter or number. Maximum 200 characters.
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

## Crediting Into an Allocation

The credit endpoint accepts an optional `allocation_key`. The allocation must exist on the reward item and be active, otherwise the request fails with a `400` under `allocation_key`. Leave it out, or send `null`, to credit General allocation.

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

The debit endpoint accepts two optional fields that decide which points can be spent.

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

## Reading Balances and Transactions

**Balance per allocation**

`GET /api/v1/profiles/{profile_id}/reward-item-balances/{reward_item_id}/allocation-balances/` returns one row per allocation. General allocation is always first, and archived allocations are included with `allocation_status: "archived"`. The token must belong to the profile itself.

| Filter | Description |
| --- | --- |
| `allocation_id` | Allocation id |
| `allocation_key` | One or more keys. Repeat the parameter or separate with commas. Use `general_allocation` for General allocation. |
| `allocation_name` | One or more names, matched case-insensitively |
| `allocation_status` | `active` or `archived` |

Different filters combine with AND. Several values of one filter combine with OR.

**Transactions**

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

## Managing Allocations With the API

Allocations are managed under `/api/v1/reward-items/{reward_item_id}/allocations/`.

| Action | Request | Notes |
| --- | --- | --- |
| List | `GET /` | Filter with `status`. Ordered by key. General allocation is not listed. |
| Create | `POST /` | Body: `key` and `name`. Returns `201`. |
| Retrieve | `GET /{allocation_id}/` | |
| Update | `PATCH` or `PUT /{allocation_id}/` | Only `name` can change. |
| Archive | `POST /{allocation_id}/archive/` | Returns `400` if the allocation is not active. |
| Unarchive | `POST /{allocation_id}/unarchive/` | Returns `400` if the allocation is not archived. |

Reads need any valid token. Creating, updating, archiving, and unarchiving need a producer access token. `DELETE` is not supported and returns `405`.

***

## Constraints

* The key cannot be changed after creation, and `general_allocation` cannot be used as a key.
* Allocations cannot be deleted, only archived.
* Allocations belong to one reward item. A key only has to be unique within its reward item.
* Credits can only go into active allocations.