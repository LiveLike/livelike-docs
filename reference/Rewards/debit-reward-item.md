---
api:
  file: engagement-suite.json
  operationId: debit-reward-item
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
```json
{
  "text": "Requires Producer Access Token",
  "sidebar": true
}
```

## Allocations

By default a debit is taken from the General allocation. To spend from named allocations of the reward item, send `allocation_keys`; they are drained in the order given. `include_general_allocation` controls whether the General allocation is also used.

## Additional request fields

| Field | Type | Description |
| --- | --- | --- |
| `allocation_keys` | array of strings, optional | Keys of the allocations to spend from, drained in this order. Keys are case-sensitive. Omit to debit the General allocation only. |
| `include_general_allocation` | boolean, optional | Whether the General allocation can also be spent. Defaults to `true` without `allocation_keys` and `false` with them. |
| `idempotency_key` | string, optional | Client-supplied dedup token (max 255 chars). Replaying the same key returns the existing transaction instead of creating a duplicate. |
| `leaderboard_ids` | array of strings, optional | Leaderboard UUIDs to update. If provided, only those are updated; if `[]`, none; if omitted, all linked leaderboards. |

## Additional response fields

| Field | Type | Description |
| --- | --- | --- |
| `transacted_by_id` | string (uuid) | ID of the profile that made the debit. |
| `transacted_by_nickname` | string | Nickname of the profile that made the debit. |
| `idempotency_key` | string or `null` | The idempotency key the debit was created with. |
| `leaderboards_updated` | array of IDs | Leaderboards updated by the debit. |
| `allocation_splits` | array | Points taken per allocation, in the order drained: `{ "allocation_key", "amount" }`. `general_allocation` is the key for the General allocation. Always sums to the debited amount. |

### Example response

```json
{
  "id": "a9c7becd-ebf5-45d8-9cf1-99d7df1f114d",
  "new_balance": 91,
  "created_at": "2021-09-21T22:06:39.906193Z",
  "description": "purchased a signed cap at a discounted price",
  "custom_data": "{\"key\":\"key1\"}",
  "attributes": [{ "key": "size", "value": "medium" }],
  "reason": "merch purchase",
  "transacted_by_id": "b2d3a6a0-5c1f-4f0e-8d57-1d7e2b9c4a10",
  "transacted_by_nickname": "producer",
  "idempotency_key": "order-8841",
  "leaderboards_updated": [],
  "allocation_splits": [
    { "allocation_key": "summer-campaign", "amount": 3 },
    { "allocation_key": "general_allocation", "amount": 2 }
  ],
  "prizeout_balance": null
}
```

### Errors

A 400 is returned, and nothing is debited, if an allocation key is unknown, repeated or archived, if `include_general_allocation` is `false` without `allocation_keys`, or if the selected allocations do not hold enough points.

```json
{ "allocation_keys": { "detail": "Allocation 'gold' doesn't exist for this reward item" } }
```
