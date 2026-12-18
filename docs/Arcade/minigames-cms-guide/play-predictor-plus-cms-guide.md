---
title: Play Predictor + CMS Guide (Early Access)
hidden: false
---
Play Predictor + is a match prediction game. Fans predict what will happen in each fixture, like the winner, the score or the number of goals, and earn points when they're right. Fixtures can come from a live data feed or a CSV file, and you mark the answers and give out points in the Control Panel.

> 📘 Early Access
>
> Play Predictor + is in Early Access. Screens and options may change. Talk to your LiveLike team before you plan a launch around it.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-the-game) · [Fixtures](#2-tournament) · [Questions](#6-questions) · [Control Panel](#mark-answers-and-give-out-points) · [Add to your site](#add-the-game-to-your-site-or-app) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Play Predictor +** from the list of games.

Games are split into **Current & Upcoming** and **History**. Each row shows where its fixtures come from (for example **CSV**), how many fixtures it has, and its status (**LIVE** or **INACTIVE**). Click **Create New**, type a name and click **Create** to start a new one.

Click the **⋯** menu next to a game to open its **Control Panel**, **Preview**, **Edit**, **Rename** or **Delete** it. A live game also has **Unpublish**.

## Quick start

1. **[Tournament](#2-tournament)** - connect a live data feed, or upload your fixtures as a CSV.
2. **[Rewards](#5-rewards)** - pick a reward item and the leaderboards you want.
3. **[Questions](#6-questions)** - keep the default questions or choose your own, and set the points.
4. Click **Finish** on the last step. **This puts the game live straight away.**
5. After each match, [mark the answers and give out points](#mark-answers-and-give-out-points) in the Control Panel.

## Set up the game

Setup takes 9 steps. **Next Step** saves each one, and you can click any step in the left menu to go back to it. Hover over the **?** or **i** next to a field for a quick explanation.

In the examples below we upload two Harbour League fixtures: Northside FC v Riverside United and Harbour City v Lakeview Rovers.

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Welcome](#1-welcome) | Welcome, nickname, how to play, terms and rules screens | Optional (defaults provided) |
| [2. Tournament](#2-tournament) | Where the fixtures come from | Yes |
| [3. Media Library](#3-media-library) | Team and player images | Optional |
| [4. Layout](#4-layout) | How fixtures are shown and when predictions open and lock | Optional (defaults provided) |
| [5. Rewards](#5-rewards) | Reward items and leaderboards | Yes, if you want points to count |
| [6. Questions](#6-questions) | The questions for each fixture and their points | Yes (defaults provided) |
| [7. Meta](#7-meta) | Sharing and a follow-on button | Optional |
| [8. Theme](#8-theme) | Logos, fonts, colours and backgrounds | Optional (default theme) |
| [9. Localization](#9-localization) | Other languages | Optional |

### 1. Welcome

Each screen can be turned on or off:

* **Welcome Screen** - shown before the game. Turn on **Always Show Welcome Screen** to show it on every visit. When it's off, fans only see it the first time.
* **Nickname Selection Screen** - new fans pick a nickname for the leaderboard. Set the **Nickname Title** and **Nickname Sub Text**. Turn on **Editable Nickname** so fans can change it later from their profile icon.
* **How to Play** - a **Title** and **Description**.
* **Show Terms & Conditions** - your terms text and the **Button Label**, for example "Start Playing".
* **Rules Screen** - a **Title** and **Description**.

[↑ Back to all steps](#set-up-the-game)

### 2. Tournament

Choose where the fixtures come from.

**Live Data Feed** - fixtures and results come from a sports data provider. Pick the **Provider**, then select the tournament, teams and fixtures. Turn on **Auto-add new fixtures** to add new fixtures as they're announced. Feed access is set up by your LiveLike team, so ask them which providers and tournaments are available to you.

**CSV Upload** - click **Download Template**, fill it in, and click **Click to upload CSV**. Each row is one fixture:

`MATCH_ID,TEAM_A,TEAM_B,MATCH_TIME,ROUND,VENUE,TOURNAMENT`

* **MATCH_ID** - your own ID for the fixture, for example DOC001.
* **MATCH_TIME** - in UTC, written like `2027-01-09T15:00:00Z`.

The fixtures you loaded show in a table, with a bin icon to remove any row.

<Image align="center" width="600px" src="https://files.readme.io/03db2c7ad892af0792eddc6384205e2bf676c69837640d64446b424622e004b2-pp-02-fixtures.jpg" />

> 📘 Live feed or CSV?
>
> With a live data feed, answers can be resolved automatically by AI. With a CSV, you enter the correct answers yourself in the [Control Panel](#mark-answers-and-give-out-points).

[↑ Back to all steps](#set-up-the-game)

### 3. Media Library

The teams from your fixtures are listed on the left. Click a team to see its players.

* **Add Player** - add players one at a time, for questions like "Who will be the top scorer?".
* **Upload Media** - upload a CSV to update names and images. Only the `NAME` and `IMAGE_URL` columns can be edited. Click **Download Template** for the layout.

<Image align="center" width="600px" src="https://files.readme.io/455dd2268f711c06b8d32ff8ccd1fb5dd7d9acc4516acd4f442fff397b4ea314-pp-03-media.jpg" />

[↑ Back to all steps](#set-up-the-game)

### 4. Layout

**Schedule type:**

* **Multiple** - fans see a list of fixtures. **Visibility** sets when fixtures appear: **All Time**, **Daily**, **Weekly**, **Monthly** or **Custom**. Tick **Group by round** to group them by the Round in your fixtures instead.
* **One by One** - fans see one fixture at a time. You also set how long results stay visible after kickoff, or keep them **Until next match**.

**Extras you can turn on:**

| Option | What fans see |
| :--- | :--- |
| **Played fixtures only** | The Results tab only shows fixtures the fan predicted. By default, it shows all past fixtures |
| **Community picks** | After picking, the percentage of fans who chose each answer. Shows once at least 10 fans have predicted a question |
| **Player count** | How many fans have predicted each fixture |
| **Match thread for every fixture** | A moderated comment thread for each upcoming fixture, created a few at a time, nearest kickoff first |
| **Match insight** | The big moment of the match, after results are confirmed. On live-feed games, AI writes it and you can edit or hide it in the Control Panel. On other games, you write it there |

**Prediction timing** (in UTC):

* **Predictions open** - how long before kickoff fans can start predicting, for example 24 hours. Or turn on **Always ON**.
* **Predictions lock** - how long before kickoff predictions close, for example 1 hour.

You can change the timing for a single fixture in the Control Panel.

<Image align="center" width="600px" src="https://files.readme.io/73f454173c21ee7d41f07fe6e6ce52b67ec28b5aa556490206580badf4162a7d-pp-04-layout.jpg" />

[↑ Back to all steps](#set-up-the-game)

### 5. Rewards

* **Select reward items** - pick up to 2. Leaderboards made for this game are linked to the first one.
* **Leaderboard types** - tick **Fixture**, **Round**, **Overall**, **Monthly** or **Weekly**. These are created for you when points are given out.
* **Link existing leaderboards** - add leaderboards you already have, so points count there too.
* **Show Rewards in Game** - show fans the points for each question.
* **Points label** - the word fans see next to their score, for example "Points" or "Coins".

<Image align="center" width="600px" src="https://files.readme.io/d55ad0a84b14f47d314672cec9a5f1191662f19be87ac27a53f1216c2ef2dea2-pp-05-rewards.jpg" />

[↑ Back to all steps](#set-up-the-game)

### 6. Questions

A new game starts with 5 default questions. You can keep them, change them or add your own.

* **Question flow** - **Global** uses the same questions for every fixture. **Fixture-wise** lets each fixture have its own.
* **Point system** - **Global** gives every question the same points. **Individual** lets you set points per question.
* **Correct Points** and **Participation Points** - points for a right answer, and points just for taking part.
* **Add Question** - pick a type, then write the question:

| Type | How fans answer | Example |
| :--- | :--- | :--- |
| **Head to Head** | Pick one of two options | Who will win the match? |
| **Slider** | Pick a number from a range | How many goals will be scored? |
| **Match Score** | Enter a score | What will the final score be? |
| **Dropdown** | Pick from a list | Who will be the top scorer? |

* **Browse Suggestions** - choose from a library of ready-made questions, grouped into Match Outcome, Scoring, Half-Time, Cards, Events, Players, Fan Engagement and Team-scoped. Each one is labelled to show if AI can resolve it on a live-feed game.

<Image align="center" width="600px" src="https://files.readme.io/d86d3e64da94b856923dbbab3d871e760aba8f0ed55da594ad4b8184d6191876-pp-06-questions.jpg" />

[↑ Back to all steps](#set-up-the-game)

### 7. Meta

* **Enable Share** - fans can share their predictions.
* **Next Best Action** - a button in the "Predictions Submitted" pop-up that opens a page of your choice. Set the **Button Label** and **Button URL**. Leave the URL blank to hide it.

[↑ Back to all steps](#set-up-the-game)

### 8. Theme

* **Theme & Brand** - click **Edit** to choose an existing theme, start a new one or upload one, and set the **Brand Logo** (60 x 60, up to 1 MB), **Game Logo** (text or a 180 x 180 image) and the **Primary** and **Secondary** fonts.
* **Screens** - pick a screen (Welcome Screen, Information, Fixtures, Match Thread, Widgets, Leaderboard, Prediction Submitted, Unsaved Changes, Results Out) and set its background colour or image (at least 600 x 1300, up to 1 MB), with an optional tint.
* **Other colours** - hover over an element in the preview to highlight it, then click to change its colour.

<Image align="center" width="600px" src="https://files.readme.io/f50d6dab8484f9ec1354c9643259f06cae477895dd03fda170e7fb556beba7c8-pp-08-theme.jpg" />

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme shows in every game that uses it. To brand one game on its own, click **Edit** and choose **New** first.

> 📘 This is the stock design
>
> In the CMS you can change colours, logos, images, fonts and text, but the layout stays the same. If you want a different layout, talk to your LiveLike team about building your own front end.

[↑ Back to all steps](#set-up-the-game)

### 9. Localization

Add languages with **Add language**, or use **Download Template** and **Upload CSV** to translate in a file. The **Translations** list shows every piece of text, with filters for **Missing only** and **Has issues**. Turn on **Show Language Switcher** to let fans switch language from the game header.

Click **Finish** when you're done. **Finish puts the game live straight away.** To take it down, choose **Unpublish** in the **⋯** menu.

## Mark answers and give out points

1. Choose **Control Panel** in the **⋯** menu next to the game.
2. In **Select Fixture**, filter by **Past**, **Future**, **Pending**, **Resolved**, **Distributed** or **Cancelled**, or search by team, ID or venue. Click a fixture.

<Image align="center" width="600px" src="https://files.readme.io/2faccf6864974dfc837148b5063940700c728b8238744ad697482f28e78381b8-pp-cp-1.jpg" />

3. In **Questions & Resolution** you can:
   * change the **Prediction Window** for this fixture, or turn on **Always On**
   * turn the **Match thread** on or off for this fixture
   * pick the **Correct Answer** for each question, and add **Info for players**
   * use **Cancel Match** if the fixture doesn't go ahead
4. Click **Save**. When every question is answered, click **Distribute** to give out the points.

<Image align="center" width="600px" src="https://files.readme.io/4c86ed79465f5154ec8ce2244bab32171254ca5680c1d2d15f4dbac71e015370-pp-cp-2.jpg" />

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to try the game as a fan would.
2. Play Predictor + doesn't have an **Embed Code** option in the menu. Ask your LiveLike team for the details your web team needs, and share the [Technical Integration Guide](https://docs.livelike.com/docs/arcade) with them.

## Common questions

| Question | Answer |
| :--- | :--- |
| **I clicked Finish and the game went live** | That's expected for Play Predictor +. Choose **Unpublish** in the **⋯** menu to take it down. |
| **Do I have to enter answers myself?** | With a CSV, yes, in the [Control Panel](#mark-answers-and-give-out-points). With a live data feed, answers can be resolved by AI. |
| **Can I use my own fixtures?** | Yes. Choose **CSV Upload** in [Tournament](#2-tournament) and fill in the template. |
| **What time zone are fixture times in?** | UTC. Write them like `2027-01-09T15:00:00Z`. |
| **When can fans predict?** | From **Predictions open** until **Predictions lock**, set in [Layout](#4-layout). Change it for one fixture in the Control Panel. |
| **Can each fixture have different questions?** | Yes. Choose **Fixture-wise** in [Questions](#6-questions). |
| **Points aren't showing** | Pick a reward item in [Rewards](#5-rewards), then click **Distribute** in the Control Panel once answers are in. |
| **A match was called off** | Open it in the Control Panel and click **Cancel Match**. |
| **Where's the Embed Code?** | Play Predictor + doesn't have **Embed Code** in its menu yet. Ask your LiveLike team how to add it to your site or app. |

Need something that isn't covered here? Contact your LiveLike team.