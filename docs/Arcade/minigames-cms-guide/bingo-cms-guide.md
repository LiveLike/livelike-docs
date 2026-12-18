---
title: Bingo CMS Guide (Early Access)
hidden: false
---
Bingo is a play-along game for live matches. Each fan gets a card of match events, like "Goal Scored" or "Both Teams Score". As the match goes on, events that happen are marked off, and fans win points and prizes for every marked cell and for completing patterns like a row or a full house.

> 📘 Early Access
>
> Bingo is in Early Access. Screens and options may change. Talk to your LiveLike team before you plan a launch around it.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-bingo) · [Events](#6-events) · [Points and prizes](#9-rewards) · [Control Panel](#run-a-match-in-the-control-panel) · [Add to your site](#add-the-game-to-your-site-or-app) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Bingo** from the list of games.

Each row shows where its fixtures come from (for example **CSV**), how many fixtures it has, and its status (**DRAFT**, **LIVE** or **INACTIVE**). Click **Create New**, type a name and click **Create** to start a new game.

Click the **⋯** menu next to a game to open its **Control Panel**, **Preview**, **Edit** or **Delete** it.

## Quick start

1. **[Sports & Tournaments](#2-sports--tournaments)** - connect a live data feed, or upload your fixtures as a CSV.
2. **[Game Setup](#5-game-setup)** - choose the winning patterns.
3. **[Events](#6-events)** - pick at least 24 events for the cards.
4. **[Rewards](#9-rewards)** - set the points, the pattern prizes and the leaderboards.
5. Click **Publish** on the last step to publish the game.
6. On match day, [run the match in the Control Panel](#run-a-match-in-the-control-panel).

## Set up Bingo

Setup takes 13 steps. **Next Step** saves each one, and you can click any step in the left menu to go back to it. If a step shows "Please fill in all required fields", look for the empty field on that step.

In the examples below we upload one Harbour League fixture: Northside FC v Riverside United.

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Welcome](#1-welcome) | Welcome, nickname, how to play, terms and rules screens | Optional (defaults provided) |
| [2. Sports & Tournaments](#2-sports--tournaments) | The sport and where fixtures come from | Yes |
| [3. Media Library](#3-media-library) | Team and player images | Optional |
| [4. Layout](#4-layout) | How fixtures are listed, and when fans can join | Optional (defaults provided) |
| [5. Game Setup](#5-game-setup) | Card grid and winning patterns | Yes (defaults provided) |
| [6. Events](#6-events) | The events that can appear on cards | Yes |
| [7. Tickets](#7-tickets) | How cards are filled | Optional (defaults provided) |
| [8. Products](#8-products) | The prizes | Optional |
| [9. Rewards](#9-rewards) | Points, pattern prizes, limits and leaderboards | Yes (defaults provided) |
| [10. Meta](#10-meta) | Sharing and a follow-on button | Optional |
| [11. Game Copy](#11-game-copy) | Every piece of text fans see | Optional (defaults provided) |
| [12. Theme](#12-theme) | Fonts, colours and backgrounds | Optional (default theme) |
| [13. Localization](#13-localization) | Other languages, then **Publish** | Optional |

### 1. Welcome

Turn each screen on or off: **Welcome Screen** (with optional **Welcome Text**), **Nickname Selection Screen**, **How to Play**, **Show Terms & Conditions** (with a **Terms Link**, **Terms Link Text** and **Button Label**) and **Rules Screen** (with an optional **Rules Image**).

[↑ Back to all steps](#set-up-bingo)

### 2. Sports & Tournaments

Pick the **Sport**, then choose where fixtures come from:

* **Live Data Feed** - fixtures come from a sports data provider. Pick the tournament, teams and fixtures, and turn on **Auto-add new fixtures** to add new ones as they're announced. Feed access is set up by your LiveLike team, so ask them what's available to you.
* **CSV Upload** - click **Download Template**, fill it in, and upload it. Each row is one fixture: `MATCH_ID,TEAM_A,TEAM_B,MATCH_TIME,ROUND,VENUE,TOURNAMENT`. Times are in UTC, written like `2027-01-16T15:00:00Z`.

<Image align="center" width="600px" src="https://files.readme.io/db3e357c5e347ff29e0e5bce88650a329a96bf59291fb61804a6573723404208-bi-02-fixtures.jpg" />

[↑ Back to all steps](#set-up-bingo)

### 3. Media Library

The teams from your fixtures are listed on the left. Click a team to see its players and add more. To update names and images in bulk, upload a CSV (only the `NAME` and `IMAGE_URL` columns can be edited).

[↑ Back to all steps](#set-up-bingo)

### 4. Layout

* **Schedule Type** - **Multiple** lists several fixtures, **One by One** shows one at a time.
* **Round-based Fixtures** - group fixtures by the Round in your fixtures.
* **Fixture Visibility** - when fixtures appear in the list. **All Time** shows them all as soon as the game is live.
* **Show results only for participated fixtures** - the Results tab only shows fixtures the fan joined.
* **Prediction timing** (UTC) - how long before kickoff fans can join, or **Always ON**, and when joining closes.

[↑ Back to all steps](#set-up-bingo)

### 5. Game Setup

* **Grid** - **5x5** (24 cells). The grid is locked once the game is live. **9x3** is marked **Coming soon**.
* **Winning Conditions** - tick the patterns that win: **Per Event** (points for every marked cell), **Any Row**, **Any Column**, **Diagonal**, **X Pattern**, **Four Corners**, **Postage Stamp** and **Full House**. Click **Add custom pattern** to draw your own.

<Image align="center" width="600px" src="https://files.readme.io/9be04889ba29bfa6d10dfc5142bc12fd402b45f5930495904fb2e1b60c199663-bi-05-game-setup.jpg" />

[↑ Back to all steps](#set-up-bingo)

### 6. Events

Events are the things that can happen in a match. Each one has an occurrence: **Common**, **Uncommon**, **Rare** or **Exceptional**. By default, rarer events are worth more points.

1. Tick the events you want from the library, or tick the box at the top of the list to select them all. Filter by occurrence or search by name.
2. Select at least 24. The counter at the top shows how many you have.
3. Click **Add custom event** for your own, or upload a CSV with `event_id, label, occurrence, image_url, description` (click **Download Template** for the layout).

**Player events** - add events about a squad player for a single fixture, like a named player scoring. They only appear on cards for that match.

<Image align="center" width="600px" src="https://files.readme.io/df17ba48221d66c7d6ea4b5871425b4331187aed1c4e2700e594b65fb3dfa08b-bi-06-events.jpg" />

[↑ Back to all steps](#set-up-bingo)

### 7. Tickets

* **Randomize event positions per card** - each fan's card is laid out differently.
* **Composition** - the share of cells for each occurrence, which must total 100%. The default is 50% Common, 30% Uncommon, 20% Rare and 0% Exceptional. Next to each one you can limit which events are used. Choose **Global** for all fixtures or **Fixture-wise** to set it per fixture.

<Image align="center" width="600px" src="https://files.readme.io/ce4319cee6c3b8e26b43c8ae7b269f80d338545141d2df1e0fabb33b2591704e-bi-07-tickets.jpg" />

[↑ Back to all steps](#set-up-bingo)

### 8. Products

The prizes fans can win for completing patterns. **Better luck next time!** is built in. Click **Add product** to add your own. The product form is the same one used in [Spin The Wheel](https://docs.livelike.com/docs/spin-the-wheel-cms-guide#3-create-products).

[↑ Back to all steps](#set-up-bingo)

### 9. Rewards

Open **How scoring works** at the top of the step for a summary.

* **Base points (per occurrence)** - points for every marked cell. The defaults are 10 Common, 15 Uncommon, 25 Rare and 50 Exceptional. Base points are never capped.
* **Bonus rewards (pattern completion)** - for each winning pattern, pick a **Reward product** and the **Bonus points**.
* **Exempt from bonus cap** - always give the Full House prize, even after the cap below is reached.
* **Fallback product** - given when a pattern's prize is out of stock. If it's empty or also out of stock, fans get "Better luck next time".
* **Guardrails**:
  * **Max bonus rewards / ticket** and **Max rewards / user** - 0 means no limit.
  * **Delay before Claim opens** - 30 to 300 seconds, so late decisions can settle before fans claim.
  * **Claim window after full-time** - 60 to 3600 seconds.
  * **Award bonus points for each line** - pay bonus points for every completed line, not once per pattern.
* **Points label** and **Leaderboards** - pick reward items and tick **Fixture**, **Round**, **Overall**, **Monthly** or **Weekly**.

<Image align="center" width="600px" src="https://files.readme.io/a1096976b6d6cfc9dc9b7e6acdad23b98c49064a0d7ea3dc3282185966bbafdc-bi-09-rewards.jpg" />

[↑ Back to all steps](#set-up-bingo)

### 10. Meta

* **Enable sharing** - fans can share their result.
* **Next Best Action** - a button in the result pop-up that opens a page of your choice. Leave the URL blank to hide it.

[↑ Back to all steps](#set-up-bingo)

### 11. Game Copy

Every piece of text fans see, one tab per screen: Fixtures, Countdown, Game, Win Conditions, Events, Ticker, Leaderboard, Reward Panel, Rewards History, Result, Error, Locked, Ticket rules and Common. Welcome text is set in [Welcome](#1-welcome).

[↑ Back to all steps](#set-up-bingo)

### 12. Theme

* **Theme & brand** - the theme, game name and **Primary** and **Secondary** fonts.
* **Screens** - pick a screen (Welcome, Fixtures, Game, Leaderboard, Rewards History, Information, Error) and set its background colour or image, with an optional tint.
* **Other colours** - hover over an element in the preview to highlight it, then click to change its colour.

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme shows in every game that uses it. To brand one game on its own, start a new theme first.

> 📘 This is the stock design
>
> In the CMS you can change colours, fonts, backgrounds and text, but the layout stays the same. If you want a different layout, talk to your LiveLike team about building your own front end.

[↑ Back to all steps](#set-up-bingo)

### 13. Localization

The **Translations** list shows every piece of text. Add languages and turn on **Show Language Switcher** to let fans switch language from the game header.

Click **Publish** when you're done. This publishes the game, so only click it when you're ready to go live.

## Run a match in the Control Panel

1. Choose **Control Panel** in the **⋯** menu next to the game.
2. In **Select Fixture**, filter by **Live**, **Past**, **Future**, **Pending**, **Resolved**, **Distributed** or **Cancelled**, or search. Click a fixture.

<Image align="center" width="600px" src="https://files.readme.io/dd4ad647d066efc1477509f7dde53ba98b7aa7fa63ae3c92bfc21ef3915f7112-bi-cp-1.jpg" />

3. In **Event Resolution**, each event shows how it's resolved. For a CSV game, set the score, then use **Start match** and **End match**. Use **Cancel Match** if the fixture doesn't go ahead.

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to try the game as a fan would.
2. Bingo doesn't have an **Embed Code** option in the menu. Ask your LiveLike team for the details your web team needs, and share the [Technical Integration Guide](https://docs.livelike.com/docs/arcade) with them.

## Common questions

| Question | Answer |
| :--- | :--- |
| **"Please fill in all required fields"** | A required field on that step is empty. Check the step you're on. |
| **How many events do I need?** | At least 24, the number of cells on a 5x5 card. |
| **Can I change the grid later?** | No. The grid is locked once the game is live. |
| **Why are some events worth more?** | Points depend on occurrence. Rarer events are worth more, set in [Rewards](#9-rewards). |
| **What if a prize runs out?** | Fans get the **Fallback product**, or "Better luck next time" if there isn't one. |
| **Can I limit prizes per fan?** | Yes. Use **Max bonus rewards / ticket** and **Max rewards / user** in [Rewards](#9-rewards). |
| **Can I save without publishing?** | Yes. Each **Next Step** saves your work, and the game stays a **DRAFT** until you click **Publish**. |
| **Where's the Embed Code?** | Bingo doesn't have **Embed Code** in its menu yet. Ask your LiveLike team how to add it to your site or app. |

Need something that isn't covered here? Contact your LiveLike team.