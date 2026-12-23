---
title: Reward Caps
excerpt: Limit how much users can earn, per reward item and per reward table action
deprecated: false
hidden: false
metadata:
  robots: index
---
Reward caps control how much users can earn, so you can manage point inflation and stop abuse. There are two levels:

| | Reward item cap | Reward table cap |
| --- | --- | --- |
| Set on | A reward item | One action in a reward table |
| Limits | The total amount of the reward item a user earns | How many times, and how often, one action pays out |
| Counts | Credits from every selected source combined: quests, widgets, streaks, direct credits and more | That one reward table action only |
| Periods | Day, week or month | Day or month, plus an optional cooldown between rewards |
| When reached | The credit is reduced to fit, or refused | The action earns nothing |

A reward table cap is the narrower of the two: it covers one way of earning, while a reward item cap covers all of them. You can use either one, or both together. When both apply to a credit, the stricter limit wins.

> 📘 Example
>
> "Users can earn at most 500 Coins per week, from any source" is a **reward item cap**.
>
> "Watching a video pays out at most 3 times a day, and at most once every 10 minutes" is a **reward table cap**.

***

## Reward Item Cap

A reward item cap limits how much of a reward item a user can earn in a day, week or month. Once a user reaches the cap, further credits from the counted sources are reduced to fit, or refused, until the next period starts.

Each reward item can have one cap. Items without a cap behave exactly as before.

### Settings

| Setting | Description |
| --- | --- |
| **Amount** | The most a user can earn of the reward item in one period. A whole number, 1 or more. |
| **Period** | `day`, `week` or `month`. A day starts at midnight, a week on Monday, a month on the 1st. |
| **Timezone** | The timezone the period starts in, for example `America/New_York`. Defaults to `UTC`. |
| **Sources** | Which ways of earning count toward the cap. Credits from sources not selected are never limited. Defaults to all sources. |
| **Enabled** | Turn the cap off without deleting it. While it's off, nothing is limited and nothing counts. |

Usage is tracked per user and per period. Nothing needs resetting: when a new period starts, every user starts again from zero.

The cap counts what was actually credited, after any [Reward Multiplier](doc:reward-multiplier) is applied. Concurrent credits for the same user are processed one after another, so they can never take a user past the cap.

### Sources

| Source | API value | What counts |
| --- | --- | --- |
| Direct credit | `direct_credit` | The [Credit Reward Item](ref:credit-reward-item) API, and single and bulk credits from the CMS |
| Quests | `quest` | Quest rewards |
| Streaks | `streak_milestone` | Streak milestone rewards |
| Status tiers | `tier_benefit` | Status tier benefits |
| Widgets | `widget` | Widget rewards |
| Reward table | `reward_table` | Rewards from reward table actions, after any [reward table cap](#reward-table-cap) |

### What Doesn't Count

- Spending: orders, Prizeout and transfers never change a user's usage.
- Refunds and rejected orders: these give back points the user already spent, so they're never counted and never reduced by the cap.
- Credits sent with the cap overridden (see below).

### When a Credit Reaches the Cap

Say a reward item has a cap of 50 per day, and a user has earned 40 today.

**Direct credit (API)**

| Request | Result |
| --- | --- |
| Credit 5 | 200. 5 credited; usage is now 45. |
| Credit 30 | 200. Only 5 credited, because that's what was left; usage is now 50. |
| Credit 10 | 400 `reward_cap_reached`. Nothing is credited and no transaction is created. |

The response always shows what happened:

- `requested_amount`: the amount asked for.
- `awarded_amount`: the amount actually credited. Show your users this number.
- `cap_status`: `null` when credited as requested, `"capped"` when the cap credited less, and `"ignored"` when the cap was overridden.

See [Credit Reward Item](ref:credit-reward-item) for the full request and response.

**Quests, streaks, status tiers, widgets and reward tables**

These credits are reduced to fit in the same way. When the user has nothing left of the cap, the reward is still recorded, with 0 points. The quest, milestone or benefit counts as rewarded, so the user can't claim it again later.

**CMS credits**

The credit forms show the cap under the amount. Single and bulk credits over the cap are reduced to fit, and capped transactions are tagged **Capped** in the user's transaction history and in the bulk credit job details. When a user has reached the cap, a single credit credits nothing unless you override it.

### Overriding the Cap

To credit the full amount for a one-off, such as a goodwill credit, send `ignore_reward_cap: true` on the [Credit Reward Item](ref:credit-reward-item) request, or turn on **Override cap** on the CMS credit form.

An overridden credit is credited in full and doesn't count toward the user's usage. It's recorded with `cap_status: "ignored"` and tagged **Cap override** in the CMS. The override applies to that one credit only.

### Setting Up a Reward Item Cap

**In the CMS**

1. Go to **Rewards** and create a reward item, or open an existing one and click **Edit**.
2. In **Reward Item Capping**, set **Cap earnings at**: the amount, the period and the timezone.
3. Under **Counts credits from**, choose the sources that should count.
4. Save.

**Through the API**

Create a cap on an existing reward item with a producer token:

```bash
curl --request POST \
  --url https://cf-blast.livelikecdn.com/api/v1/reward-items/{reward_item_id}/reward-cap/ \
  --header 'Authorization: Bearer {producer token}' \
  --header 'Content-Type: application/json' \
  --data '{
    "amount": 500,
    "period": "week",
    "timezone": "America/New_York",
    "sources": ["quest", "widget", "streak_milestone"]
  }'
```

You can also set the cap while creating or updating the reward item, by sending a `reward_cap` object with the same fields to [Create Reward Item](ref:create-reward-item). The reward item's `reward_cap` field shows the current cap, or `null` when there's none.

| Endpoint | What it does |
| --- | --- |
| [Get Reward Cap](ref:get-reward-cap) | Read the cap |
| [Create Reward Cap](ref:create-reward-cap) | Add a cap to a reward item that has none |
| [Replace Reward Cap](ref:replace-reward-cap) | Set the whole cap, creating it if needed |
| [Update Reward Cap](ref:update-reward-cap) | Change only the fields you send |
| [Delete Reward Cap](ref:delete-reward-cap) | Remove the cap |

### Changing a Reward Item Cap Over Time

Changes apply from the very next credit. Past transactions are never changed.

- **Changing the amount:** what users have already earned this period still counts. If you lower the amount below what a user has earned, they can't earn more until the next period.
- **Changing the period or timezone:** what users have earned in the current period carries over, so a change can't be used to earn the full amount again straight away. For example, switching from `day` to `week` on a Wednesday counts Monday-to-Wednesday earnings toward the week.
- **Changing the sources:** applies to credits from now on.
- **Turning the cap off:** credits made while it's off aren't limited and don't count when you turn it back on.
- **Deleting the cap:** removes the cap and its usage. A cap you create later starts from zero.
- **Adding a cap:** it starts counting from the moment it's created. Earlier earnings in the same period don't count.

***

## Reward Table Cap

A reward table cap is set on one action in a [reward table](doc:reward-actions), for example "watched a video". It limits that action only, by counting how many times it pays out rather than how many points it gives. It has two parts, which you can use on their own or together:

1. **Reward limit**: the most times a user can be rewarded for the action in a calendar day or month.
2. **Rate limit**: the shortest time allowed between two rewards for the action.

When the action is blocked by either one, the user earns nothing for it. Other actions and other ways of earning the same reward item aren't affected.

### Reward Limit

| Setting | API field | Description |
| --- | --- | --- |
| **Enable Reward Limit** | `is_enabled` | Turns the reward limit on or off. |
| **Max Rewardable Actions** | `action_limit_count` | The most times the action pays out per period. |
| **Time Window** | `duration` | `day` (calendar day) or `month` (calendar month). |
| **Timezone** | `timezone` | IANA timezone the day or month starts in, for example `UTC`. It can't be changed once set. |

For example, "users can earn rewards for watching videos at most 3 times per day".

### Rate Limit

| Setting | API field | Description |
| --- | --- | --- |
| **Enable Rate Limit** | `is_enabled` | Turns the rate limit on or off. |
| **Cooldown** | `frequency` | How many units must pass between two rewards. 1 or more. |
| **Unit** | `unit` | `minute`, `hour` or `day`. The cooldown can be at most 365 days. |

For example, "users can earn a reward for watching a video at most once every 10 minutes". The first time a user does the action, there's nothing to wait for.

### How It's Checked

The reward limit is checked first. If it passes, the rate limit is checked. Both must pass for the action to pay out.

| Scenario | Reward limit | Rate limit |
| --- | --- | --- |
| At most 3 rewards per calendar day | 3 per `day` | Off |
| At most once every 10 minutes | Off | 10 `minute` |
| At most 5 rewards per day, with 5 minutes between them | 5 per `day` | 5 `minute` |

### Setting Up a Reward Table Cap

**In the CMS**

1. Open the reward table and add or edit an action.
2. Turn on **Enable Reward Limit**, **Enable Rate Limit**, or both, and fill in the fields that appear.
3. Save.

The reward table shows each action's capping type (Reward Limit, Rate Limit, Both or No Cap), its max rewardable actions and its time period.

**Through the API**

Send `reward_limit` and `rate_limit` when you [create a reward table entry](ref:create-reward-table-entry):

```bash
curl --request POST \
  --url https://cf-blast.livelikecdn.com/api/v1/reward-tables/{reward_table_id}/entries/ \
  --header 'Authorization: Bearer {producer token}' \
  --header 'Content-Type: application/json' \
  --data '{
    "reward_item_id": "{reward_item_id}",
    "reward_item_amount": 10,
    "action": "watch-video",
    "reward_limit": {
      "is_enabled": true,
      "action_limit_count": 3,
      "duration": "day",
      "timezone": "America/New_York"
    },
    "rate_limit": {
      "is_enabled": true,
      "frequency": 10,
      "unit": "minute"
    }
  }'
```

[Get Reward Table Entry](ref:get-reward-table-entry) returns the same `reward_limit` and `rate_limit` objects.

***

## Using Both Together

A reward table action that pays out a capped reward item goes through both caps:

1. The **reward table cap** decides whether the action pays out at all.
2. If it does, the **reward item cap** decides how much of the amount fits, when the reward item's cap counts the `reward_table` source.

For example, with a reward item cap of 50 Coins per day and a "watch a video" action worth 20 Coins, limited to 3 times a day:

| Video watched today | Reward table cap | Reward item cap | Credited |
| --- | --- | --- | --- |
| 1st | Pays out | 20 of 50 used | 20 |
| 2nd | Pays out | 40 of 50 used | 20 |
| 3rd | Pays out | Only 10 left | 10 |
| 4th | Blocked: daily limit reached | Not checked | 0 |

***

## Frequently Asked Questions

**Which cap should I use?**<br />Use a reward item cap to limit the total a user earns of a reward item, whatever the source. Use a reward table cap to stop one action being repeated too often. Use both when you need both.

**Does a cap limit a user's balance?**<br />No. Caps limit how fast points are earned, not how many a user can hold. Spending and refunds never change usage.

**Can a reward item have more than one cap?**<br />No, one reward item cap per reward item. Use its sources to choose what it covers. Each reward table action can have its own reward table cap as well.

**When does a weekly reward item cap reset?**<br />At midnight on Monday, in the cap's timezone.

**What do I show my users when a credit is capped?**<br />Use `awarded_amount` from the credit response. It's the amount actually credited.

**Do caps affect Reward Item Expiry?**<br />No. Each credited point follows the reward item's [expiry](doc:reward-item-expiry) settings as usual.

**Who can create or change a cap?**<br />Anyone with a producer token for the application. Reading a reward item cap needs no token.
