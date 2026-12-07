---
title: Reward Item Earning Cap
excerpt: Limit how much of a reward item a user can earn per day, week or month
---
A reward cap limits how much of a reward item a user can earn in a day, week or month. Once a user reaches the cap, further credits from the counted sources are reduced to fit, or refused, until the next period starts.

Use it to control point inflation and liability: for example, "users can earn at most 500 Coins per week, from quests, widgets and streaks combined".

Each reward item can have one cap. Items without a cap behave exactly as before.

***

## How It Works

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
| Reward table | `reward_table` | Rewards from reward table actions |

### What Doesn't Count

- Spending: orders, Prizeout and transfers never change a user's usage.
- Refunds and rejected orders: these give back points the user already spent, so they're never counted and never reduced by the cap.
- Credits sent with the cap overridden (see below).

***

## What Happens When a Credit Reaches the Cap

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

***

## Reward Cap vs Rewards Table Capping

They solve different problems and can be used together.

| | Reward cap | [Rewards Table Capping](doc:rewards-table-capping) |
| --- | --- | --- |
| Set on | A reward item | A single reward table action |
| Limits | The total amount of the reward item earned | How many times one action pays out, and how often |
| Counts | Credits from every selected source combined | That one action only |

When both apply to a credit, the stricter limit wins.

***

## Setting Up Via CMS

1. Go to **Rewards** and create a reward item, or open an existing one and click **Edit**.
2. In **Reward Item Capping**, set **Cap earnings at**: the amount, the period and the timezone.
3. Under **Counts credits from**, choose the sources that should count.
4. Save.

## Setting Up Via API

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

***

## Managing a Cap Over Time

Changes apply from the very next credit. Past transactions are never changed.

- **Changing the amount:** what users have already earned this period still counts. If you lower the amount below what a user has earned, they can't earn more until the next period.
- **Changing the period or timezone:** what users have earned in the current period carries over, so a change can't be used to earn the full amount again straight away. For example, switching from `day` to `week` on a Wednesday counts Monday-to-Wednesday earnings toward the week.
- **Changing the sources:** applies to credits from now on.
- **Turning the cap off:** credits made while it's off aren't limited and don't count when you turn it back on.
- **Deleting the cap:** removes the cap and its usage. A cap you create later starts from zero.
- **Adding a cap:** it starts counting from the moment it's created. Earlier earnings in the same period don't count.

***

## Frequently Asked Questions

**Does the cap limit a user's balance?**<br />No. It limits how fast points are earned, not how many a user can hold. Spending and refunds never change usage.

**Can a reward item have more than one cap?**<br />No, one cap per reward item. Use the sources to choose what it covers.

**When does a weekly cap reset?**<br />At midnight on Monday, in the cap's timezone.

**What do I show my users when a credit is capped?**<br />Use `awarded_amount` from the credit response. It's the amount actually credited.

**Does the cap affect Reward Item Expiry?**<br />No. Each credited point follows the reward item's [expiry](doc:reward-item-expiry) settings as usual.

**Who can create or change a cap?**<br />Anyone with a producer token for the reward item's application. Reading a cap needs no token.
