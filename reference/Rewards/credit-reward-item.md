---
api:
  file: engagement-suite.json
  operationId: credit-reward-item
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

## Additional request fields

| Field | Type | Description |
| --- | --- | --- |
| `allocation_key` | string, optional | Key of an active allocation on the reward item to credit into (max 200 chars). Omit or send `null` to credit the General allocation. Returns a 400 if the reward item has no active allocation with this key. |
| `idempotency_key` | string, optional | Client-supplied dedup token (max 255 chars). Replaying the same key returns the existing transaction instead of creating a duplicate. |
| `expires_at` | date, optional | Date after which the credited points stop counting toward the balance. Must be today or later and no later than the reward item's `earning_ends_at`. |
| `ignore_reward_cap` | boolean, optional | Credit the full amount even if a reward cap applies. Applies to this request only. |

## Additional response fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | string (uuid) | ID of the credit transaction. |
| `transacted_by_id` | string (uuid) | ID of the profile that made the credit. |
| `transacted_by_nickname` | string | Nickname of the profile that made the credit. |
| `expires_at` | datetime or `null` | When the credited points stop counting: the earlier of the requested `expires_at` and the end of the reward item's `earning_ends_at` day. `null` if neither is set. |
| `idempotency_key` | string or `null` | The idempotency key the credit was created with. |
| `allocation_key` | string or `null` | Allocation the points were credited into. `null` for the General allocation. |
| `leaderboards_updated` | `"all"` or array of IDs | `"all"` when `leaderboard_ids` was omitted from the request; otherwise the leaderboard IDs that were updated. |

### Example response

```json
{
  "id": "3f5c1c52-8a1e-4b1f-9c0e-6f0a2f4d7b11",
  "new_balance": 91,
  "created_at": "2021-09-21T22:06:39.906193Z",
  "description": "attended an away game vs Atlanta Braves on April 30th",
  "custom_data": "{\"key\":\"key1\"}",
  "attributes": [{ "key": "size", "value": "medium" }],
  "reason": "attend a game",
  "transacted_by_id": "b2d3a6a0-5c1f-4f0e-8d57-1d7e2b9c4a10",
  "transacted_by_nickname": "producer",
  "expires_at": "2026-12-31T23:59:59.999999Z",
  "idempotency_key": "signup-bonus-123",
  "allocation_key": "summer-campaign",
  "leaderboards_updated": "all",
  "requested_amount": 30,
  "awarded_amount": 20,
  "cap_status": "capped",
  "prizeout_balance": null
}
```

### Allocation error

```json
{ "allocation_key": { "detail": "No active allocation with this key on the reward item." } }
```
