---
title: Mini Leagues
excerpt: Let fans compete in small groups on any leaderboard of your app.
deprecated: false
hidden: false
metadata:
  title: Mini Leagues | LiveLike Developer Hub
  description: >-
    Mini leagues let fans rank against friends, colleagues or a hand-picked group on
    any leaderboard of your application.
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: leaderboards
      title: Leaderboards
---
## Overview

A mini league is a small group of fans who are ranked against each other. Fans create leagues for their friends or office, and producers create leagues for groups they choose, such as a sponsor's customers or a fan club.

A mini league has no score of its own. It ranks its members on a [leaderboard](https://docs.livelike.com/docs/leaderboards) that already exists in your app, and you choose that leaderboard on each request. The same league can show this week's leaderboard on one screen and the season leaderboard on another, without any setup.

> 📘 Mini leagues use your existing leaderboards
>
> Fans keep earning points the way they already do. A mini league only filters a leaderboard down to its members and ranks them within the group.

## Mini League Basics

Each mini league has these properties:

* An **ID**, a unique identifier that never changes.
* A **Key**, a readable identifier that is unique in your app, such as `office-fc-7k2m`. It is generated from the name when you leave it out, and the owner can change it. Keys are 3 to 64 characters: lowercase letters, numbers, and single hyphens or underscores.
* A **Name**, and an optional description, logo and banner.
* A **Visibility**: `public` leagues can be found and joined by anyone in the app; `private` leagues need a join code.
* **Requires approval**: when on, joining creates a request that the owner or an admin approves.
* An optional **Member limit**.
* A **Category**: `fan_league` when a fan made it with their own token, `producer_league` when a producer made it.
* A **Status**: `active` or `archived`.
* Optional **Attributes**, key/value tags such as `team=chelsea` or `season=2026`, that you can filter leagues by.
* An optional **Custom ID**, your own identifier for the league, unique in your app.

## Members, Roles and Statuses

Every fan in a league has one membership with a role and a status.

| Role | What they can do |
|---|---|
| `owner` | Edit or delete the league, manage admins and members, approve requests. One per league. |
| `admin` | Approve requests, ban or remove members, promote members to admin, regenerate the join code. |
| `member` | See the league, its members and its standings. |

| Status | Meaning |
|---|---|
| `pending` | The fan asked to join a league that requires approval. |
| `joined` | The fan is a member and appears in the standings. |
| `banned` | The fan can't join again until the ban is lifted. |

Producers can do everything an owner can, and also archive leagues, add members directly and hand a league to a new owner.

## Fan League: Create, Share and Join

A fan creates a private league with their own access token. They become its owner, and the league gets a join code.

```curl Create a league
curl -X POST "https://cf-blast.livelikecdn.com/api/v1/applications/{client_id}/mini-leagues/" \
  -H "Authorization: Bearer {fan_access_token}" \
  -H "Content-Type: application/json" \
  -d '{"name": "Office FC", "visibility": "private"}'
```

The response includes `join_code`, `invite_link` and `invite_message`. Show the share sheet with these values. Only joined members and producers see the join code.

A friend joins with only the code, so your app doesn't need the league ID:

```curl Join by code
curl -X POST "https://cf-blast.livelikecdn.com/api/v1/applications/{client_id}/mini-leagues/join/" \
  -H "Authorization: Bearer {friend_access_token}" \
  -H "Content-Type: application/json" \
  -d '{"join_code": "K7M2QX9P"}'
```

The first join returns `201` with the new membership. Joining again returns `200` with the same membership, so retries are safe. Codes are not case-sensitive. A wrong code answers "not found", so a private league can't be discovered by guessing.

If the code leaks, the owner or an admin can [regenerate it](https://docs.livelike.com/reference/ml-regenerate-the-join-code). The old code stops working immediately.

## Approval Leagues

Set `requires_approval` to `true` when only some fans should get in. Joining then creates a membership with status `pending`.

The owner or an admin lists the requests and approves or rejects them:

```curl List pending requests
curl "https://cf-blast.livelikecdn.com/api/v1/applications/{client_id}/mini-leagues/{mini_league_id}/members/?status=pending" \
  -H "Authorization: Bearer {owner_access_token}"
```

```curl Approve a request
curl -X PATCH "https://cf-blast.livelikecdn.com/api/v1/applications/{client_id}/mini-league-members/{membership_id}/" \
  -H "Authorization: Bearer {owner_access_token}" \
  -H "Content-Type: application/json" \
  -d '{"status": "joined"}'
```

To reject a request, [delete the membership](https://docs.livelike.com/reference/ml-remove-reject-or-unban). A fan can cancel their own request by [leaving](https://docs.livelike.com/reference/ml-leave-a-mini-league).

> 📘 Turning approval off lets pending requests in
>
> When the owner sets `requires_approval` back to `false`, pending requests become members straight away, oldest first, until the member limit is reached. Anyone left over stays pending and gets in the next time they try to join.

## Producer League: Add Fans Directly

A producer creates a league with a producer token. It becomes a `producer_league`. The producer can add fans directly, skipping join codes and approval, by profile ID, by your own custom ID, or both:

```curl Add members
curl -X POST "https://cf-blast.livelikecdn.com/api/v1/applications/{client_id}/mini-leagues/{mini_league_id}/members/" \
  -H "Authorization: Bearer {producer_token}" \
  -H "Content-Type: application/json" \
  -d '{"profile_ids": ["0c5d9a7e-6b1f-4a3e-9d2c-8f7e6a5b4c3d"], "custom_ids": ["crm-42"]}'
```

```json Response
{
  "added": 1,
  "results": [
    {"profile_id": "0c5d9a7e-6b1f-4a3e-9d2c-8f7e6a5b4c3d", "result": "added"},
    {"custom_id": "crm-42", "result": "not_found"}
  ]
}
```

Up to 1,000 IDs can be sent in one call. Each one gets a result: `added`, `already_member`, `banned`, `league_full` or `not_found`. Profiles are handled in the order you send them, so in a league with a member limit the first ones get the last places. Only producers can add members; fans join themselves.

## Show Standings

Pick any leaderboard in your app and ask for the league's standings on it:

```curl League standings
curl "https://cf-blast.livelikecdn.com/api/v1/applications/{client_id}/mini-leagues/{mini_league_id}/leaderboards/{leaderboard_id}/entries/" \
  -H "Authorization: Bearer {fan_access_token}"
```

```json Response
{
  "next": "https://.../entries/?cursor=...",
  "previous": null,
  "results": [
    {"profile_id": "...", "profile_nickname": "Priya", "score": 120, "rank": 1},
    {"profile_id": "...", "profile_nickname": "Sam", "score": 95, "rank": 2}
  ]
}
```

* Ranks are within the league: the best member is rank 1, whatever their rank on the full leaderboard.
* Members who haven't scored on that leaderboard yet are listed last with a score of 0.
* Pages hold up to 100 rows. Follow the `next` and `previous` URLs to move between pages.
* Only joined members and producers can see a league's standings.

Two more requests cover the usual screens:

* **The fan's own row**: [a member's standing](https://docs.livelike.com/reference/ml-a-member-s-standing) returns one member's score and rank, so you can pin "You: 7th" above the list.
* **A "My leagues" tab**: [my leagues on a leaderboard](https://docs.livelike.com/reference/ml-my-leagues-on-a-leaderboard) returns every league the fan has joined, each with their score and rank on that leaderboard.

## Find Leagues

[List mini leagues](https://docs.livelike.com/reference/ml-list-mini-leagues) returns public leagues plus the private leagues the fan has joined or asked to join. Useful filters:

* `membership_status=joined` for the fan's own leagues, or `membership_status=none` for leagues they could join.
* `search` for a name or key.
* `attributes=team:chelsea` to show leagues for one team; repeat it to require several tags.
* `visibility`, `category`, `requires_approval`, `status`, `created_by_id`, and created-date ranges.

You can also get a single league by its [key](https://docs.livelike.com/reference/ml-get-a-mini-league-by-key) or [custom ID](https://docs.livelike.com/reference/ml-get-a-mini-league-by-custom-id). Producers can pass `member_profile_id` to see the leagues of any fan.

## Invite Links and Messages

Producers set an app-wide default invite link and message in the [mini league settings](https://docs.livelike.com/reference/ml-update-settings). Every league returns them as `invite_link` and `invite_message`, unless a producer sets a different link or message on that league. The values are returned as stored, so your app can fill in the league's name or code before sharing. They are only returned to fans who can join the league.

## Good to Know

* **When the owner leaves**, ownership moves to the fan they choose with `new_owner_profile_id`, otherwise to the longest-serving admin, otherwise to the longest-serving member.
* **When the last member leaves**, the league is deleted. Pending requests don't keep it alive.
* **Banned fans** can't rejoin. Delete the banned membership to lift the ban. The owner, an admin or a producer can also ban a fan who hasn't joined yet.
* **Switching visibility**: making a league private creates a join code; making it public removes it. Existing members and requests stay as they are.
* **Archived leagues** stay readable, including their standings, but take no joins, edits, role changes or approvals. Only producers archive and unarchive.
* **Member limits** count joined members only. Pending requests take no place until they are approved.

## API Reference

Every request is documented in the [Mini Leagues API reference](https://docs.livelike.com/reference/mini-league-leagues).
